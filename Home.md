# Welcome to the OSS_File_Comparing_Program wiki! It is the program that compare files' information on Linux or Ubuntu!!

## -파일 두개의 정보를 불러올 변수
### struct stat stat1, stat2;

## -파일 수정 시간을 불러올 변수
### struct tm *time1, *time2;

## -파일 정보를 불러오는 함수 (file1)
### void filestat1(void);
## -파일 정보를 불러오는 함수 (file2)
### void filestat2(void);

## -파일 수정 시간을 불러오는 함수
### void filetime1(void);
## -파일 수정 시간을 불러오는 함수
### void filetime2(void);

## -파일 사이즈를 비교하는 함수
### void sizecmp(void);
## -블락 사이즈를 비교하는 함수
### void blockcmp(void);

## -수정날짜를 비교하는 함수 (월/일)
### void datecmp(void);
## -수정시간를 비교하는 함수 (시/분)
### void timecmp(void);