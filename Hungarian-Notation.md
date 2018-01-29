# Hungarian Notation

|Prefix|Category|Description|Example|
|:-------|:-------|:----------|:--------|
|`a`|Type modifier|array of|`int anSomeArray[10];`|
|`b`|Exact type|_Bool, bool, BOOL|`bool bBreakNow;`|
|`by`|Exact type|BYTE (unsigned char)|`unsigned char byMagic;`|
|`c16`|Exact type|char16_t|`char16_t c16CodeUnit;`|
|`c32`|Exact type|char32_t|`char32_t c32CodePoint;`|
|`ch`|Exact type|char|`char chLookahead;`|
|`d`|Exact type|double|`double dRatio;`|
|`dw`|Exact type|DWORD (unsigned long)|`DWORD dwBytesRead, dwBytesWritten;`|
|`e`|General|enumerations|`enum { kNormal, kTerminated } eState;`|
|`f`|Exact type|float|`float fDistance;`|
|`fn`|General|functions|`DWORD (*__stdcall pfnThreadProc)(void *);`|
|`g_`|Storage and linkage modifier|static storage duration with external linkage|`extern int g_nMtFlag;`|
|`h`|General|handles|`HANDLE hFile;`|
|`i`||||
|`j`|General|labels|`jExit: return 0;`|
|`k`|General|immutable objects|`constexpr char32_t kReplacement = 0xFFFD;`|
|`l`|Type modifier|long (int, unsigned, double) | default int|`long lResult;`|
|`ll`|Type modifier|long long (int, unsigned) | default int|`long long llOffset;`|
|`m_`|Storage and linkage modifier|private non-static members|`struct StateBlock { unsigned m_uFlags; };`|
|`n`|Exact type|int, ptrdiff_t, ssize_t, intptr_t, imax_t|`int nResult;`|
|`n16`|Exact type|int16_t, int_fast16_t, int_least16_t|`int16_t n16Direction;`|
|`n32`|Exact type|int32_t, int_fast32_t, int_least32_t|`int32_t nAltitude;`|
|`n64`|Exact type|int64_t, int_fast64_t, int_least64_t|`int64_t nOffset;`|
|`n8`|Exact type|int8_t, int_fast8_t, int_least8_t|`int8_t n8Choice;`|
|`o`||||
|`p`|Type modifier|pointer to, unique_ptr to, shared_ptr to | default void|`unsigned char *pbyPayload;`|
|`qw`|Exact type|QWORD (unsigned long long)|`ULONGLONG qwFileSize;`|
|`r`||||
|`s_`|Storage and linkage modifier|static storage duration with internal or no linkage|`static ConditionVariable s_condTermination;`|
|`s16z`|Exact type|pointer to zero-terminated cv char16_t|`const char16_t *pc16zSource;`|
|`s32z`|Exact type|pointer to zero-terminated cv char32_t|`const char32_t *pc32zDestination;`|
|`sch`|Exact type|signed char|`signed char schComplementedLength;`|
|`sh`|Type modifier|short (int, unsigned) | default int|`short shPageOffset;`|
|`sz`|Exact type|pointer to zero-terminated cv char|`const char *pszData;`|
|`t_`|Storage and linkage modifier|thread storage duration|`thread_local void *t_pCache;`|
|`u`|Exact type|unsigned, size_t, uintptr_t, uintmax_t|`unsigned uIndex;`|
|`u16`|Exact type|uint16_t, uint_fast16_t, uint_least16_t|`uint16_t u16Mask;`|
|`u32`|Exact type|uint32_t, uint_fast32_t, uint_least32_t|`uint32_t u32Checksum;`|
|`u64`|Exact type|uint64_t, uint_fast64_t, uint_least64_t|`uint64_t u64FileSize;`|
|`u8`|Exact type|uint8_t, uint_fast8_t, uint_least8_t|`uint8_t u8Flags;`|
|`un`|General|unions|`union { uint8_t au8[4]; uint32_t u32; } unEndianProbe;`|
|`v`|General|unspecified object types|`Mutex vMapMutex;`|
|`w`|Exact type|WORD (unsigned short)|`WORD wCharAttributes;`|
|`wc`|Exact type|wchar_t|`wchar_t wcCodeUnit;`|
|`wsz`|Type modifier|pointer to zero-terminated cv wchar_t|`const wchar_t *pwszMessage;`|
|`x_`|Storage and linkage modifier|private non-static members|`class FancyClass { private: std::uint64_t x_u64BitsTotal; };`|
|`y_`|Storage and linkage modifier|protected non-static members|`class FancyBase { protected: std::uint64_t x_u64BitsTotal; };`|
|`z`||||
