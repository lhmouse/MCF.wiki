# Hungarian Notation

# Hungarian Notation

|Prefix|Category|Description|Example|
|:-----|:-------|:----------|:------|
|`a`|Type modifier|An array of|`int anSomeArray[10];`|
|`b`|Exact type|`_Bool`/`bool`/`BOOL`|`bool bBreakNow;`|
|`by`|Exact type|`BYTE` (aka `unsigned char`)|`unsigned char byMagic;`|
|`c16`|Exact type|`char16_t`|`char16_t c16CodeUnit;`|
|`c32`|Exact type|`char32_t`|`char32_t c32CodePoint;`|
|`ch`|Exact type|`char`|`char chLookahead;`|
|`d`|Exact type|`double`|`double dRatio;`|
|`dw`|Exact type|`DWORD` (aka `unsigned long`)|`DWORD dwBytesRead, dwBytesWritten;`|
|`e`|General|_Enumerations_|`enum { kNormal, kTerminated } eState;`|
|`f`|Exact type|`float`|`float fDistance;`|
|`fn`|General|_Functions_ and functors, including _closure objects_|`DWORD (*__stdcall pfnThreadProc)(void *);`|
|`g_`|Storage and linkage modifier|_Static storage duration_ with _external linkage_|`extern int g_nMtFlag;`|
|`h`|General|Handles|`HANDLE hFile;`|
|`i`||||
|`j`|General|_Labels_|`jExit: return 0;`|
|`k`|General|Immutable objects|`constexpr char32_t kReplacement = 0xFFFD;`|
|`l`|Type modifier|`long`, additionally as modifiers for `int`/`unsigned`/`double`|`long lResult;`|
|`ll`|Type modifier|`long long`, additionally as modifiers for `int`/`unsigned`|`long long llOffset;`|
|`m_`|Storage and linkage modifier|A _public_ _non-static_ _data member_|`struct StateBlock { unsigned m_uFlags; };`|
|`n`|Exact type|`int`/`ptrdiff_t`/`ssize_t`/`intptr_t`/`intmax_t`|`int nResult;`|
|`n16`|Exact type|`int16_t`/`int_fast16_t`/`int_least16_t`|`int16_t n16Direction;`|
|`n32`|Exact type|`int32_t`/`int_fast32_t`/`int_least32_t`|`int32_t nAltitude;`|
|`n64`|Exact type|`int64_t`/`int_fast64_t`/`int_least64_t`|`int64_t nOffset;`|
|`n8`|Exact type|`int8_t`/`int_fast8_t`/`int_least8_t`|`int8_t n8Choice;`|
|`o`||||
|`p`|Type modifier|A _pointer_/`unique_ptr`/`shared_ptr` to | default void|`unsigned char *pbyPayload;`|
|`qw`|Exact type|`ULONGLONG` (aka `unsigned long long`)|`ULONGLONG qwFileSize;`|
|`r`||||
|`s_`|Storage and linkage modifier|_Static storage duration_ with _internal or no linkage_|`static ConditionVariable s_condTermination;`|
|`s16z`|Exact type|A pointer to a _zero-terminated string_ of _cv_ `char16_t`s|`const char16_t *pc16zSource;`|
|`s32z`|Exact type|A pointer to a _zero-terminated string_ of _cv_ `char32_t`s|`const char32_t *pc32zDestination;`|
|`sch`|Exact type|`signed char`|`signed char schComplementedLength;`|
|`sh`|Type modifier|`short`, additionally as modifiers for `int`/`unsigned|`short shPageOffset;`|
|`sz`|Exact type|A pointer to a _zero-terminated string_ of _cv_ `char`|`const char *pszData;`|
|`t_`|Storage and linkage modifier|_Thread storage duration_|`thread_local void *t_pCache;`|
|`u`|Exact type|`unsigned`/`size_t`/`uintptr_t`/`uintmax_t`|`unsigned uIndex;`|
|`u16`|Exact type|`uint16_t`/`uint_fast16_t`/`uint_least16_t`|`uint16_t u16Mask;`|
|`u32`|Exact type|`uint32_t`/`uint_fast32_t`/`uint_least32_t`|`uint32_t u32Checksum;`|
|`u64`|Exact type|`uint64_t`/`uint_fast64_t`/`uint_least64_t`|`uint64_t u64FileSize;`|
|`u8`|Exact type|`uint8_t`/`uint_fast8_t`/`uint_least8_t`|`uint8_t u8Flags;`|
|`un`|General|`Unions`|`union { uint8_t au8[4]; uint32_t u32; } unEndianProbe;`|
|`v`|General|An object unspecified otherwise|`Mutex vMapMutex;`|
|`w`|Exact type|`WORD` (aka `unsigned short`)|`WORD wCharAttributes;`|
|`wc`|Exact type|`wchar_t`|`wchar_t wcCodeUnit;`|
|`wsz`|Type modifier|A pointer to a _zero-terminated string_ of _cv_ `wchar_t`|`const wchar_t *pwszMessage;`|
|`x_`|Storage and linkage modifier|A _private_ _non-static_ _data member_|`class FancyClass { private: std::uint64_t x_u64BitsTotal; };`|
|`y_`|Storage and linkage modifier|A _protected_ _non-static_ _data member_|`class FancyBase { protected: std::uint64_t x_u64BitsTotal; };`|
|`z`||||
