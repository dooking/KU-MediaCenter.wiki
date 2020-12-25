## ✔️ 목표

→ moment 라이브러리를 이용하여 날짜 관련 로직 작성하기

## 📖 설치

```markup
npm install moment
```

## 🔍 사용법

### 1. moment 객체 import 해오기

```jsx
// import
const moment = require('moment');

// 현재 날짜 및 시간 값 반환
moment()
// 날짜를 직접 지정할 수 있음
moment('2020-12-26','YYYY-MM-DD');
```

### 2. Format을 이용하여 형식 설정

```jsx
moment().format('MMMM Do YYYY, h:mm:ss a'); // December 26th 2020, 12:32:04 am
moment().format('dddd');                    // Saturday
moment().format("MMM Do YY");               // Dec 26th 20
moment().format('YYYY [escaped] YYYY');     // 2020 escaped 2020
moment().format();
```

### 3. 시간에 대한 월, 일, 요일 출력

```jsx
moment().day()                          // 날짜
moment().year()                         // 년
moment().month()                        // 월
moment().date()                         // 일
moment().hours()                        // 시간
moment().minutes()                      // 분
moment().seconds()                      // 초
```

### 4. 상대적인 시간 계산

```jsx
moment("20111031", "YYYYMMDD").fromNow(); // 9 years ago
moment("20120620", "YYYYMMDD").fromNow(); // 9 years ago
moment().startOf('day').fromNow();        // 35 minutes ago
moment().endOf('day').fromNow();          // in a day
moment().startOf('hour').fromNow();       // 35 minutes ago
```

### 5. 날짜 연산 기능

```jsx
moment().calendar();                      // Today at 12:35 AM
moment().add(10, 'days');
moment().subtract(10, 'days');
```

## 🇰🇷 한국 시간 설정

### 1. moment-timzone 설치

```jsx
npm install moment-timezone
```

### 2. 한국 시간 설정

```jsx
const moment = require('moment');
require('moment-timezone'); 
moment.tz.setDefault("Asia/Seoul");
```

## ⚙️ Util 함수 작성

→ **getDate** : 해당하는 날짜를 "년-월-일" 형식으로 반환

→ **getHour** : 해당하는 날짜의 시간을 반환

→ **getNextDate** : 해당하는 날짜의 다음 날짜를 반환

```jsx
const moment = require('moment');
require('moment-timezone');
moment.tz.setDefault("Asia/Seoul");

const getDate = (date) => {
    return moment(date).format("YYYY-MM-DD");   
}

const getHour = (date) => {
    return moment(date).hour();
}

const getNextDate = (date) => {
    return getDate(moment(date).add(1,'days'))
}

module.exports = { getDate, getHour, getNextDate };
```

> 참고 자료   

https://momentjs.com/