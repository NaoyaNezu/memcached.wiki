# memoryの確保
memcachedでは後述のようにslabという単位でメモリを扱う．  
memoryの確保はitemのsetコマンド実行時に空いているslabが存在していない時，mallocで１slab分の領域（通常は１MB）を確保している．（memcached.c内のmemory_allocate関数）  
ただし，memcachedの実行時に”-L”オプションを合わせて実行することで，事前にまとめてメモリ領域を確保しておき，slabclass[0]でまとめて管理しておき，必要に応じてこのページプールからslab割当を行うという仕様で実行することもできる．どちらの形式で実行されているかはbool型のpreallocateという変数で管理される．


# slabについて
memcachedでは，メモリの割り当てを slab という単位で行う．　slabを区切るサイズ（chunk size）ごとにslabclassと呼ばれる単位で管理する．  
新たなデータを格納するときには，格納するデータサイズに合ったchunk sizeによってどのslabclassに割り当てるかを決める．

<img src="https://user-images.githubusercontent.com/80235029/130391337-4ce554f2-b4a2-43fc-bafd-81efd5112746.png" width="600px">


## 実際のコード上のslab管理
### slabclass_t構造体（slab.c）
実際のコード上において，slab classは以下のslabclass_tという構造体で管理される．

```
typedef struct {
    unsigned int size;      ⇛chunk size
    unsigned int perslab;   ⇛各スラブにつき，何個のchunkがあるかを示す

    void *slots;           　　⇛　itemが次に格納されるアドレス
    unsigned int sl_curr;   ⇛割り当て可能な残りのchunkの数

    unsigned int slabs;     ⇛slab classに割り当てられているslabの個数

    void **slab_list;       ⇛slabのリストのアドレスを保持．各スラブの先頭アドレスはslab_list[i]で参照可能
    unsigned int list_size; ⇛slab listの長さ
} slabclass_t;
```

### slabclass［］（slab.c）
各slabclass_t構造体は，slabclass［MAX_NUMBER_OF_SLAB_CLASSES］という配列で管理される．  
デフォルトではMAX_NUMBER_OF_SLAB_CLASSES = 64である（memcached.h内）


<img src="https://user-images.githubusercontent.com/80235029/130429899-8dd11ae6-30e8-4be6-9d7d-24e11a8e9012.png" width="600px">

添字１〜６３の範囲には普通のslabclss_t構造体へのポインタが格納されている．  
~~添字0の指すslabclass_t構造体は他とは異なり，メモリプールとして扱われている．初期状態では全てのslabはslabclass[0]のslab_listフィールドで管理されており，他のslabclassがメモリを必要としたときには， リストの末尾のslabから割り当てられる．この挙動はslab.c内の　`get_page_from_global_pool()` 内で確認できる．~~  
※追記：slabclass[0]に最初全て割り当てる方式は，起動オプション時に -L を指定した場合のみ．それ以外の場合は，使用するときにその都度 malloc(1MB)でスラブを新たに確保している．（slab.c ⇛　memory_allocate())

```
static void *get_page_from_global_pool(void) {
    slabclass_t *p = &slabclass[SLAB_GLOBAL_PAGE_POOL];
    if (p->slabs < 1) {
        return NULL;
    }
    char *ret = p->slab_list[p->slabs - 1];
    p->slabs--;
    return ret;
}
```

# itemについて
memcachedでは，keyとvalueの組み合わせによる実際のデータをitemという構造体で管理する．データを保存するときには，itemのサイズ以上のchunk sizeを持つslabclass内のslabに保存される．

```
typedef struct _stritem {
    /* Protected by LRU locks */
    struct _stritem *next; ⇛ LRU用のnextポインタ
    struct _stritem *prev; ⇛ Hash用のポインタ
    /* Rest are protected by an item lock */
    struct _stritem *h_next;    ⇛hashに置けるnextのポインタ
    rel_time_t      time;       ⇛ 最後にアクセスされたtime
    rel_time_t      exptime;    ⇛ itemが失効するまでの時間
    int             nbytes;     ⇛ 実際のデータのサイズ
    unsigned short  refcount;  ⇛　itemの参照状態を表す．
    uint16_t        it_flags;   ⇛　Itemの状態を表す（有効か無効か，アクセス頻度が高いかなど）
    uint8_t         slabs_clsid; ⇛どのslabclassに存在しているか
    uint8_t         nkey;       ⇛keyのサイズ
    /* this odd type prevents type-punning issues when we do
     * the little shuffle to save space when not using CAS. */
    union {
        uint64_t cas;
        char end;
    } data[];
    /* if it_flags & ITEM_CAS we have 8 bytes CAS */
    /* then null-terminated key */
    /* then " flags length\r\n" (no terminating null) */
    /* then data with terminating \r\n (no terminating null; it's binary!) */
} item;
```

item構造体には，後述するLRUリストにおけるポインタ，Hashにおけるポインタ，itemのTTLやデータのサイズなどの情報が含まれる．

## slabにおけるitemの配置
itemのデータはslab上で下図のように配置される． itemはslabの末尾から割り当てられていく．　slabの大きさ（１MB）をchunk_sizeで割り，割り切れず余った部分の末尾の領域は使われない．  
また，itemに割り当てられたchunk_sizeの内，56Byteはヘッダー領域として，item構造体のデータが格納されている．　（sizeof(item）は48Byteだが，実際には56Byteがヘッダ領域に割り当てられている．CASが関係ありそう？）  
そのため，実際のデータはitemの先頭アドレスから56Byte先から格納される．　　
詳しい配置やslabの割り当てられ方などは，後述の"補足"の部分を参考にしてほしい．

<img src="https://user-images.githubusercontent.com/80235029/136646603-876a4b41-225a-4d66-923a-695f134ffc1d.png" width="800px">

## itemの管理
memcachedでは，個々のitemの管理はslabclass_t構造体が行っているわけではなく，LRUリストまたはHashテーブルを用いて行っている．  
LRUリストは，個々のitemのアクセス頻度ごとにリストを管理するためのもので，Hashテーブルは，keyに対応するvalueを検索するためのリストである．  
item構造体には，先述したように，それぞれのリストに対応するポインタを持っており,  

　　　　　LRU   ⇛ next と prev  
　　　　　Hash  ⇛ h_next  
     
をそれぞれ用いる．

## itemの割り当てと削除
前述したようにメモリの取得はslabという単位で行われる．新たにslabが割り当てられた時，slabはchunk_sizeごとに区切られ，各塊は空のitemとして初期化される．　　
それぞれの空itemはfree_listとしてポインタでつながっており，free_listの先頭は，slabclass_t構造体のslotsフィールドで参照される．　　
また，itemが削除される際は，実際にデータをメモリ上から消す処理を行うわけではなく，it_flagsフィールドの値によって，有効・無効が切り替えられ，無効なitemのアドレスはfree_listに追加される．

## itemの状態
itemの状態はitem構造体のit_flagsフィールドで管理される．各状態は，&演算と|演算によって，it_fieldsに追加・削除される．  
これによって，複数のフラグを持った状態をit_fields変数で管理することが可能である．  
各状態はmemcached.h内で以下のように定義されている．　　
```
#define ITEM_LINKED 1
#define ITEM_CAS 2

/* temp */
#define ITEM_SLABBED 4

/* Item was fetched at least once in its lifetime */
#define ITEM_FETCHED 8
/* Appended on fetch, removed on LRU shuffling */
#define ITEM_ACTIVE 16
/* If an item's storage are chained chunks. */
#define ITEM_CHUNKED 32
#define ITEM_CHUNK 64
/* ITEM_data bulk is external to item */
#define ITEM_HDR 128
/* additional 4 bytes for item client flags */
#define ITEM_CFLAGS 256
/* item has sent out a token already */
#define ITEM_TOKEN_SENT 512
/* reserved, in case tokens should be a 2-bit count in future */
#define ITEM_TOKEN_RESERVED 1024
/* if item has been marked as a stale value */
#define ITEM_STALE 2048
```

# LRUによるitemの管理
LRUリストはitem.c内のitem\*型の配列であるheads[]とtails[]で定義され，それぞれサイズはLARGEST_ID（256）である．  
headsはリストの先頭，tailsはリストの末尾のitemへのポインタをそれぞれ持ち，初期値はどちらもnilである．  
headsとtailsは大きく分けて，HOT，WARM，COLD,TEMPの4つの領域に分割されており，さらに各状態ごとにslabclass単位で分割される．  
メモリがいっぱいになったときは，COLD領域に存在するitemから優先して削除される．  

<img src="https://user-images.githubusercontent.com/80235029/130423948-97970e9d-9065-43f0-ac60-950c6329d68c.png" width="600px">

HOT，WARM，COLD，TEMP領域の配列における先頭位置はそれぞれ以下のマクロで定義されている．（items.h)
```
#define HOT_LRU 0  
#define WARM_LRU 64
#define COLD_LRU 128
#define TEMP_LRU 192
```
item構造体のslabs_clsidフィールドは，headsとtailsにおけるそのitemのインデックスを示す．  
例） slabclass1のCOLD領域にいる場合　⇛ slabs_clsid = 1 + 128 = 129

# Hashによるitemの管理
## hashテーブルはどこで管理されているか？
hashリストがどこでどのように管理されているのかを調べるために，proto_text.c内のprocess_get_command関数内を見ていくと，
どうやらlimited_get()内でhashテーブルを検索してitemを見つけているっぽい．  
memcached.cにあるlimited_get()内ではさらにitem_get()を呼び出している．

```
item* limited_get(char *key, size_t nkey, conn *c, uint32_t exptime, bool should_touch, bool do_update, bool *overflow) {
    item *it;
    if (should_touch) {
        it = item_touch(key, nkey, exptime, c);
    } else {
        it = item_get(key, nkey, c, do_update);
    }
    if (it && it->refcount > IT_REFCOUNT_LIMIT) {
        item_remove(it);
        it = NULL;
        *overflow = true;
    } else {
        *overflow = false;
    }
    return it;
}
```

item_get()はthread.c内で定義されており，hash()によりハッシュ値の計算を行い，それを引数にdo_item_get()を呼び出す．
```
item *item_get(const char *key, const size_t nkey, conn *c, const bool do_update) {
    item *it;
    uint32_t hv;
    hv = hash(key, nkey); ←hash関数の中身は後述
    item_lock(hv);
    it = do_item_get(key, nkey, hv, c, do_update); ← itemを取得する処理を呼び出す
    item_unlock(hv);
    return it;
}
```

do_item_get()はitems.c内で定義されており，さらにassoc_find()を呼び出している.  
assoc_findはassoc.c内で定義されており，どうやらこの関数の中で使われているprimary_hashtableがhashテーブルっぽい．
```
item *assoc_find(const char *key, const size_t nkey, const uint32_t hv) {
    item *it;
    unsigned int oldbucket;

    if (expanding &&
        (oldbucket = (hv & hashmask(hashpower - 1))) >= expand_bucket) ←デフォルトだとexpandingは0っぽい
    {
        it = old_hashtable[oldbucket];
    } else {
        it = primary_hashtable[hv & hashmask(hashpower)];　←primary_hashtableがハッシュテーブルっぽい？
    }

    item *ret = NULL;
    int depth = 0;
    while (it) {
        if ((nkey == it->nkey) && (memcmp(key, ITEM_key(it), nkey) == 0)) {
            ret = it;
            break;
        }
        it = it->h_next;
        ++depth;
    }
    MEMCACHED_ASSOC_FIND(key, nkey, depth);
    return ret;
}
```

## primary_hashtableの型を調べる
primary_hashtable自体はassoc.c内で以下のようにitem**型で定義されている．

```
static item** primary_hashtable = 0;
```

primary_hashtableはassoc_init()内で初期化がされている様子．

```
void assoc_init(const int hashtable_init) {
    if (hashtable_init) {
        hashpower = hashtable_init;
    }
    primary_hashtable = calloc(hashsize(hashpower), sizeof(void *)); ⇐領域を確保している
    if (! primary_hashtable) {
        fprintf(stderr, "Failed to init hashtable.\n");
        exit(EXIT_FAILURE);
    }
    STATS_LOCK();
    stats_state.hash_power_level = hashpower;
    stats_state.hash_bytes = hashsize(hashpower) * sizeof(void *);
    STATS_UNLOCK();
}
```

callocを用いて領域確保がされており，(void*)型のデータをhashsize(hashpower)個分確保している．
hashpowerはデフォルトでHASHPOWER_DEFAULT（=16)で定義されている．hashsize()はassoc.c内で以下のように定義されており，引数で受け取った分だけ1を左シフトする．

```
#define hashsize(n) ((ub4)1<<(n))
```
つまり，primary_hashtableは下図のように(void*)× 2^16（8×65536)分のデータ領域を持つことになる．

<img src="https://user-images.githubusercontent.com/80235029/130890204-fd33c537-cda4-4276-97c2-eebd15df2139.png" width="600px">

と思ったのだが，primary_hashtableにアクセスしたところ，何故かprimary_hashtable[66045]まで参照できた．（つまり要素数は66046個ということになる）
なんで確保した領域外にアクセスできるの？？？  
⇐調べたところ，C言語では確保した領域外へのアクセスも可能ではあるらしい．ただそれによるデータの安全性は保証されない．



# 補足
## itemが格納されるchunkはどのように決まるのか
~~setコマンド時に指定するデータサイズ + 63の値によって，割り当てられるslabclassが決まる．~~

~~例）  
set key1 0 0 6 ⇛ slabclass1（96Byte）  
set key2 0 0 34 ⇛ slabclass2(120Byte）~~

~~恐らくitemのヘッダが63Byteなのでは？？~~

↑上記は誤りで，正確にはitemのヘッダは56Byteであると思われる．  
key と value のデータサイズ + 3 + 56　の値によって割り当てられるslabが決められる．  

gdbによってslabclass1(chunksize = 96byte)に格納されてるitemの先頭アドレスから96Byteを文字型で出力してみた結果以下のようになった．  
ちなみにセットされているデータは（Key ⇛　key11(5Byte) ，　Value ⇛　kkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkk(32Byte)）である．  
```
(gdb) x/96c 0x7ffff43eecd0
0x7ffff43eecd0:	0 '\000'	0 '\000'	0 '\000'	0 '\000'	0 '\000'	0 '\000'	0 '\000'	0 '\000'
0x7ffff43eecd8:	0 '\000'	0 '\000'	0 '\000'	0 '\000'	0 '\000'	0 '\000'	0 '\000'	0 '\000'
0x7ffff43eece0:	0 '\000'	0 '\000'	0 '\000'	0 '\000'	0 '\000'	0 '\000'	0 '\000'	0 '\000'
0x7ffff43eece8:	104 'h'	17 '\021'	0 '\000'	0 '\000'	0 '\000'	0 '\000'	0 '\000'	0 '\000'
0x7ffff43eecf0:	34 '"'	0 '\000'	0 '\000'	0 '\000'	1 '\001'	0 '\000'	3 '\003'	0 '\000'
0x7ffff43eecf8:	1 '\001'	5 '\005'	0 '\000'	0 '\000'	0 '\000'	0 '\000'	0 '\000'	0 '\000'
0x7ffff43eed00:	9 '\t'	0 '\000'	0 '\000'	0 '\000'	0 '\000'	0 '\000'	0 '\000'	0 '\000'
0x7ffff43eed08:	107 'k'	101 'e'	121 'y'	49 '1'	49 '1'	0 '\000'	107 'k'	107 'k'
0x7ffff43eed10:	107 'k'	107 'k'	107 'k'	107 'k'	107 'k'	107 'k'	107 'k'	107 'k'
0x7ffff43eed18:	107 'k'	107 'k'	107 'k'	107 'k'	107 'k'	107 'k'	107 'k'	107 'k'
0x7ffff43eed20:	107 'k'	107 'k'	107 'k'	107 'k'	107 'k'	107 'k'	107 'k'	107 'k'
0x7ffff43eed28:	107 'k'	107 'k'	107 'k'	107 'k'	107 'k'	107 'k'	13 '\r'	10 '\n'
```
先頭アドレス（0x7ffff43eecd0)から +　５６（0x38）分だけ足したアドレス(0x7ffff43eed08）から，keyとvalueのデータが格納され始めているのが確認できる．　　
keyとvalueの間はNULLで区切られており，valueの末尾には'\r'と'\n'の二文字が含まれているため， keyとvalueの領域には入力したデータ + 3Byteのデータが格納されている．  
よってまとめると．
```
先頭から56Byteまで　⇛　itemに関するヘッダ関連のデータ
先頭から56Byte以降　⇛　実際のKeyとValueのデータ + 3Byte　　
```
が格納されている．  
したがってkey と value のデータサイズ + 3 + 56　の値によって割り当てられるslabが決められる． 


## hashアルゴリズムはjenkinsのハッシュアルゴリズムというのが使われている様子
hash()には，hash.cのhash_init()内でjenkins_hashというものが代入されている．  
ちなみにjenkins_hashの中身は，jenkins_hash.c内で定義されている．
```
hash_func hash;

int hash_init(enum hashfunc_type type) {
    switch(type) {
        case JENKINS_HASH:
            hash = jenkins_hash; ⇐ここで定義されている
            settings.hash_algorithm = "jenkins";
            break;
        case MURMUR3_HASH:
            hash = MurmurHash3_x86_32;
            settings.hash_algorithm = "murmur3";
            break;
        default:
            return -1;
    }
    return 0;
}
```
