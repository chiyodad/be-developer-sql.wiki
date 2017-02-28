# 준비물
### MySQL or MariaBD 설치하기
MAMP 설치를 권장합니다.
> https://www.mamp.info/en/downloads/   

MySQL 서버   
> https://dev.mysql.com/downloads/mysql/   

### MySQL용 GUI 클라이언트 설치하기
> heidsql(window 전용)     
https://www.heidisql.com/   
> workbench    
https://dev.mysql.com/downloads/workbench/   
> Sequelpro   
https://www.sequelpro.com/


### 데이터 DUMP 다운로드
> SQL 첫걸음(한빛미디어)
www.hanbit.co.kr/exam/2231

### 설치후 기본 세팅
* 데이터 베이스 접속
```
> mysql -uroot -p
Enter Password: 
```
* sample 데이터베이스 사용
```
mysql> show database;
mysql> use sample;
mysql> SELECT * FROM sample21;
mysql> exit; 
```
* Dump 파일 임포트
```
> mysql -uroot -p < sample.dump
Enter Password
```
# DBMS 란?
## Database Management System
## 종류

## 제품들
# SQL이란?

## SELECT 기본 문법

### SELECT FROM WHERE

### 연습문제

## 그룹 만들기
### SUM, MAX, MIN
### GROUP BY
### 연습문제

## 테이블 이어 붙이기 
### JOIN
### Key 
#### Primary Key(기본키) / Foreign Key (외래키)
### 연습문제

## 데이터 이어 붙이기
### UNION
### UNION VS UNION ALL
### 연습문제

## SQL안에 SQL 안에 SQL 안에...
### Subquery, Inline View
### 연습문제

#### 마무리