La unidad PSI_FPCStrUtils importa muchas funciones de la librería StrUtils de FPC.

Esta librería contiene bastantes funciones útiles para el manejo de cadenas de texto.

## Búsqueda y sustitución insensible a mayúsculas ##

Estas funciones sirven para la búsqueda y sustitución de texto sin distinguir letras mayúsculas y minúsculas. Aunque diferencia letras acentuadas. 

### function AnsiResemblesText(const AText, AOther: string): Boolean; ###

### function AnsiContainsText(const AText, ASubText: string): Boolean; ###

### function AnsiStartsText(const ASubText, AText: string): Boolean; ###

### function AnsiEndsText(const ASubText, AText: string): Boolean; ###

### function AnsiReplaceText(const AText, AFromText, AToText: string): string; ###

### function AnsiMatchText(const AText: string; const AValues: array of string): Boolean; ###

### function AnsiIndexText(const AText: string; const AValues: array of string): Integer; ###

## Búsqueda y sustitución sensible a mayúsculas ##

### function AnsiContainsStr(const AText, ASubText: string): Boolean; ###

### function AnsiStartsStr(const ASubText, AText: string): Boolean; ###

### function AnsiEndsStr(const ASubText, AText: string): Boolean; ###

### function AnsiReplaceStr(const AText, AFromText, AToText: string): string; ###

### function AnsiMatchStr(const AText: string; const AValues: array of string): Boolean; ###

### function AnsiIndexStr(const AText: string; const AValues: array of string): Integer; ###

---

No importado aún:

'''
function MatchStr(const AText: UnicodeString; const AValues: array of UnicodeString): Boolean;
function IndexStr(const AText: UnicodeString; const AValues: array of UnicodeString): Integer;
'''

---

## Miscellaneous ##

### function DupeString(const AText: string; ACount: Integer): string; ###
  
### function ReverseString(const AText: string): string; ###
  
---

No importado aún:

'''
function AnsiReverseString(const AText: AnsiString): AnsiString;');
'''

---

### function StuffString(const AText: string; AStart, ALength: Cardinal; const ASubText: string): string; ###
  
---

No importado aún:

'''
function RandomFrom(const AValues: array of string): string;
'''

---

### function IfThen(AValue: Boolean; const ATrue: string; const AFalse: string): string; ###
  
### function NaturalCompareText (const S1, S2 : string): Integer; ###
  
---

No importado aún:

'''
function NaturalCompareText(const Str1, Str2: string; const ADecSeparator, AThousandSeparator: Char): Integer;'''

---

## Emulación de Visual Basic ## 

Funciones que simulan el comportamiento de de sus equivalentes en Visual Basic.

CL.AddDelphiFunction(
  'function LeftStr(const AText: string; const ACount: SizeInt): string;');
CL.AddDelphiFunction(
  'function RightStr(const AText: string; const ACount: SizeInt): string;');
CL.AddDelphiFunction(
  'function MidStr(const AText: string; const AStart, ACount: SizeInt): string;');
CL.AddDelphiFunction(
  'function RightBStr(const AText: string; const AByteCount: SizeInt): string;');
CL.AddDelphiFunction(
  'function MidBStr(const AText: string; const AByteStart, AByteCount: SizeInt): string;');
CL.AddDelphiFunction(
  'function AnsiLeftStr(const AText: string; const ACount: SizeInt): string;');
CL.AddDelphiFunction(
  'function AnsiRightStr(const AText: string; const ACount: SizeInt): string;');
CL.AddDelphiFunction(
  'function AnsiMidStr(const AText: string; const AStart, ACount: SizeInt): string;');
CL.AddDelphiFunction(
  'function LeftBStr(const AText: string; const AByteCount: SizeInt): string;');
//-CL.AddDelphiFunction(
//-  'function LeftStr(const AText: WideString; const ACount: SizeInt): WideString;');
//-CL.AddDelphiFunction(
//-  'function RightStr(const AText: WideString; const ACount: SizeInt): WideString;');
//-CL.AddDelphiFunction(
//-  'function MidStr(const AText: WideString; const AStart, ACount: SizeInt): WideString;');

## Extended search and replace ## 

//CL.AddConstantN('WordDelimiters', 'set of Char').SetSet(WordDelimiters);
CL.AddConstantN('SErrAmountStrings', 'string').SetString(SErrAmountStrings);
//type
//TStringSearchOption = (soDown, soMatchCase, soWholeWord);
//TStringSearchOptions = set of TStringSearchOption;
//TStringSeachOption = TStringSearchOption;
//CL.AddDelphiFunction(
//  'function SearchBuf(Buf: PChar; BufLen: SizeInt; SelStart, SelLength: SizeInt; SearchString: String; Options: TStringSearchOptions): PChar;');
//CL.AddDelphiFunction(
//  'function SearchBuf(Buf: PChar; BufLen: SizeInt; SelStart, SelLength: SizeInt; SearchString: String): PChar;');
CL.AddDelphiFunction(
  'function PosEx(const SubStr, S: string; Offset: SizeUint): SizeInt;');
//CL.AddDelphiFunction(
//  'function PosEx(const SubStr, S: string): SizeInt;');
//CL.AddDelphiFunction(
//  'function PosEx(c:char; const S: string; Offset: SizeUint): SizeInt;');
//CL.AddDelphiFunction(
//  'function PosEx(const SubStr, S: UnicodeString; Offset: SizeUint): SizeInt;');
//CL.AddDelphiFunction(
//  'function PosEx(c: WideChar; const S: UnicodeString; Offset: SizeUint): SizeInt;');
//CL.AddDelphiFunction(
//  'function PosEx(const SubStr, S: UnicodeString): Sizeint;');
//CL.AddDelphiFunction(
//  'function StringsReplace(const S: string; OldPattern, NewPattern: array of string;  Flags: TReplaceFlags): string;');

## Delphi compat ## 

CL.AddDelphiFunction(
  'function ReplaceStr(const AText, AFromText, AToText: string): string;');
CL.AddDelphiFunction(
  'function ReplaceText(const AText, AFromText, AToText: string): string;');

## Soundex Functions ## 

//CL.AddTypeS('TSoundexLength', '1..MaxInt');

//CL.AddDelphiFunction(
//  'function Soundex(const AText: string; ALength: TSoundexLength): string;');
//CL.AddDelphiFunction(
//  'function Soundex(const AText: string): string;');

//CL.AddTypeS('TSoundexIntLength', '1..8');

//CL.AddDelphiFunction(
//  'function SoundexInt(const AText: string; ALength: TSoundexIntLength): Integer;');
CL.AddDelphiFunction(
  'function SoundexInt(const AText: string): Integer;');
CL.AddDelphiFunction(
  'function DecodeSoundexInt(AValue: Integer): string;');
CL.AddDelphiFunction(
  'function SoundexWord(const AText: string): Word;');
CL.AddDelphiFunction(
  'function DecodeSoundexWord(AValue: Word): string;');
//CL.AddDelphiFunction(
//  'function SoundexSimilar(const AText, AOther: string; ALength: TSoundexLength): Boolean;');
CL.AddDelphiFunction(
  'function SoundexSimilar(const AText, AOther: string): Boolean;');
//CL.AddDelphiFunction(
//  'function SoundexCompare(const AText, AOther: string; ALength: TSoundexLength): Integer;');
CL.AddDelphiFunction(
  'function SoundexCompare(const AText, AOther: string): Integer;');
CL.AddDelphiFunction(
  'function SoundexProc(const AText, AOther: string): Boolean;');

//Type
//  TCompareTextProc = Function(const AText, AOther: string): Boolean;
//Const
//  AnsiResemblesProc: TCompareTextProc = @SoundexProc;

// Other functions, based on RxStrUtils.
CL.AddTypeS('TRomanConversionStrictness',
  '(rcsStrict, rcsRelaxed, rcsDontCare)');

CL.AddConstantN('SInvalidRomanNumeral', 'string').SetString(
  SInvalidRomanNumeral);

//CL.AddDelphiFunction(
//  'function IsEmptyStr(const S: string; const EmptyChars: TSysCharSet): Boolean;');
CL.AddDelphiFunction(
  'function DelSpace(const S: string): string;');
//CL.AddDelphiFunction(
//  'function DelChars(const S: string; Chr: Char): string;');
CL.AddDelphiFunction(
  'function DelSpace1(const S: string): string;');
CL.AddDelphiFunction(
  'function Tab2Space(const S: string; Numb: Byte): string;');
CL.AddDelphiFunction(
  'function NPos(const C: string; S: string; N: Integer): SizeInt;');
//-CL.AddDelphiFunction(
//-  'function RPosEX(C:char;const S : AnsiString;offs:cardinal):SizeInt;');
//-CL.AddDelphiFunction(
//-  'function RPosex (Const Substr : AnsiString; Const Source : AnsiString;offs:cardinal) : SizeInt;');
// CHX overload:
CL.AddDelphiFunction(
  'function RPosEx(const Substr, Source: string; Offset: SizeUint): SizeInt;');
//-CL.AddDelphiFunction(
//-  'function RPos(c:char;const S : AnsiString):SizeInt;');
//-CL.AddDelphiFunction(
//-  'function RPos(const Substr: AnsiString; const Source: AnsiString): SizeInt;');
// CHX overload:
CL.AddDelphiFunction(
  'function RPos(const Substr: string; const Source: string): SizeInt;');
//CL.AddDelphiFunction(
//  'function AddChar(C: Char; const S: string; N: Integer): string;');
//CL.AddDelphiFunction(
//  'function AddCharR(C: Char; const S: string; N: Integer): string;');
CL.AddDelphiFunction(
  'function PadLeft(const S: string; N: Integer): string;');
CL.AddDelphiFunction(
  'function PadRight(const S: string; N: Integer): string;');
CL.AddDelphiFunction(
  'function PadCenter(const S: string; Len: SizeInt): string;');
//CL.AddDelphiFunction(
//  'function Copy2Symb(const S: string; Symb: Char): string;');
//CL.AddDelphiFunction(
//  'function Copy2SymbDel(var S: string; Symb: Char): string;');
CL.AddDelphiFunction(
  'function Copy2Space(const S: string): string;');
CL.AddDelphiFunction(
  'function Copy2SpaceDel(var S: string): string;');
//CL.AddDelphiFunction(
//  'function AnsiProperCase(const S: string; const WordDelims: TSysCharSet): string;');
//CL.AddDelphiFunction(
//  'function WordCount(const S: string; const WordDelims: TSysCharSet): SizeInt;');
//CL.AddDelphiFunction(
//  'function WordPosition(const N: Integer; const S: string; const WordDelims: TSysCharSet): SizeInt;');
//CL.AddDelphiFunction(
//  'function ExtractWord(N: Integer; const S: string;  const WordDelims: TSysCharSet): string;');
//{$IF SIZEOF(SIZEINT)<>SIZEOF(INTEGER)}
//CL.AddDelphiFunction(
//  'function ExtractWordPos(N: Integer; const S: string; const WordDelims: TSysCharSet; out Pos: SizeInt): string;');
//{$ENDIF}
//CL.AddDelphiFunction(
//  'function ExtractWordPos(N: Integer; const S: string; const WordDelims: TSysCharSet; out Pos: Integer): string;');
//CL.AddDelphiFunction(
//  'function ExtractDelimited(N: Integer; const S: string;  const Delims: TSysCharSet): string;');
//{$IF SIZEOF(SIZEINT)<>SIZEOF(INTEGER)}
//CL.AddDelphiFunction(
//  'function ExtractSubstr(const S: string; var Pos: SizeInt;  const Delims: TSysCharSet): string;');
//{$ENDIF}
//CL.AddDelphiFunction(
//  'function ExtractSubstr(const S: string; var Pos: Integer;  const Delims: TSysCharSet): string;');
//CL.AddDelphiFunction(
//  'function IsWordPresent(const W, S: string; const WordDelims: TSysCharSet): Boolean;');
CL.AddDelphiFunction(
  'function FindPart(const HelpWilds, InputStr: string): SizeInt;');
CL.AddDelphiFunction(
  'function IsWild(InputStr, Wilds: string; IgnoreCase: Boolean): Boolean;');
//CL.AddDelphiFunction(
//  'function XorString(const Key, Src: ShortString): ShortString;');
CL.AddDelphiFunction(
  'function XorEncode(const Key, Source: string): string;');
CL.AddDelphiFunction(
  'function XorDecode(const Key, Source: string): string;');
//CL.AddDelphiFunction(
//  'function GetCmdLineArg(const Switch: string; SwitchChars: TSysCharSet): string;');
CL.AddDelphiFunction(
  'function Numb2USA(const S: string): string;');
CL.AddDelphiFunction(
  'function Hex2Dec(const S: string): Longint;');
CL.AddDelphiFunction(
  'function Dec2Numb(N: Longint; Len, Base: Byte): string;');
CL.AddDelphiFunction(
  'function Numb2Dec(S: string; Base: Byte): Longint;');
CL.AddDelphiFunction(
  'function IntToBin(Value: Longint; Digits, Spaces: Integer): string;');
//-CL.AddDelphiFunction(
//-  'function IntToBin(Value: Longint; Digits: Integer): string;');
//-CL.AddDelphiFunction(
//-  'function intToBin(Value: int64; Digits:integer): string;');
CL.AddDelphiFunction(
  'function IntToRoman(Value: Longint): string;');
CL.AddDelphiFunction(
  'function TryRomanToInt(S: String; out N: LongInt; Strictness: TRomanConversionStrictness): Boolean;');
CL.AddDelphiFunction(
  'function RomanToInt(const S: string; Strictness: TRomanConversionStrictness): Longint;');
CL.AddDelphiFunction(
  'function RomanToIntDef(Const S : String; const ADefault: Longint; Strictness: TRomanConversionStrictness): Longint;');
//CL.AddDelphiFunction(
//  'procedure BinToHex(BinValue, HexValue: PChar; BinBufSize: Integer);');
//CL.AddDelphiFunction(
//  'function HexToBin(HexValue, BinValue: PChar; BinBufSize: Integer): Integer;');

//const
//  DigitChars = ['0'..'9'];
//  Brackets = ['(',')','[',']','{','}'];
//  StdWordDelims = [#0..' ',',','.',';','/','\',':','''','"','`'] + Brackets;
//  StdSwitchChars = ['-','/'];

//CL.AddDelphiFunction(
//  'function PosSet (const c:TSysCharSet;const s : ansistring ):SizeInt;');
//CL.AddDelphiFunction(
//  'function PosSet (const c:string;const s : ansistring ):SizeInt;');
//CL.AddDelphiFunction(
//  'function PosSetEx (const c:TSysCharSet;const s : ansistring;count:Integer ):SizeInt;');
//CL.AddDelphiFunction(
//  'function PosSetEx (const c:string;const s : ansistring;count:Integer ):SizeInt;');

//CL.AddDelphiFunction(
//  'procedure Removeleadingchars(VAR S : AnsiString; Const CSet:TSysCharset);');
//CL.AddDelphiFunction(
//  'procedure RemoveTrailingChars(VAR S : AnsiString;Const CSet:TSysCharset);');
//CL.AddDelphiFunction(
//  'procedure RemovePadChars(VAR S : AnsiString;Const CSet:TSysCharset);');

//CL.AddDelphiFunction(
//  'function TrimLeftSet(const S: String;const CSet:TSysCharSet): String;');
//CL.AddDelphiFunction(
//  'function TrimRightSet(const S: String;const CSet:TSysCharSet): String;');
//CL.AddDelphiFunction(
//  'function TrimSet(const S: String;const CSet:TSysCharSet): String;');


//type
//  SizeIntArray = array of SizeInt;

//CL.AddDelphiFunction(
//  'procedure FindMatchesBoyerMooreCaseSensitive(const S,OldPattern: PChar; const SSize, OldPatternSize: SizeInt; out aMatches: SizeIntArray; const aMatchAll: Boolean);');
//CL.AddDelphiFunction(
//  'procedure FindMatchesBoyerMooreCaseSensitive(const S,OldPattern: String; out aMatches: SizeIntArray; const aMatchAll: Boolean);');

//CL.AddDelphiFunction(
//  'procedure FindMatchesBoyerMooreCaseInSensitive(const S, OldPattern: PChar; const SSize, OldPatternSize: SizeInt; out aMatches: SizeIntArray; const aMatchAll: Boolean);');
//CL.AddDelphiFunction(
//  'procedure FindMatchesBoyerMooreCaseInSensitive(const S, OldPattern: String; out aMatches: SizeIntArray; const aMatchAll: Boolean);');

CL.AddTypeS('TStringReplaceAlgorithm',
  '(sraDefault, sraManySmall, sraBoyerMoore)');

//CL.AddDelphiFunction(
//  'function StringReplace(const S, OldPattern, NewPattern: string; Flags: TReplaceFlags; Algorithm : TStringReplaceAlgorithm): string;');
//CL.AddDelphiFunction(
//  'function StringReplace(const S, OldPattern, NewPattern: unicodestring; Flags: TReplaceFlags): unicodestring;');
//CL.AddDelphiFunction(
//  'function StringReplace(const S, OldPattern, NewPattern: widestring; Flags: TReplaceFlags): widestring;');
