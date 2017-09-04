# 기본 사용법

TourAPIData.getInstance().메소드이름 으로 TourAPIData 클래스 내부에 구현된 메소드를 사용할 수 있다. 

그 외의 부분은 수정하지 말 것.

# 참고 클래스

**City**

-areaCode: int

-name: String

+getCode(): int // 지역 코드 반환

+getName(): String // 이름 반환

# 메소드 목록

## City[] getMetro()

**Return:**

광역시/도의 City 배열.

**Functionality:**

City 타입 오브젝트의 배열로 시/도의 목록을 반환한다.

## String[] getMetroName()

**Return:**

광역시/도 이름의 String 배열.

**Functionality:**

String 배열로 시/도 이름의 목록을 반환한다.

## City[] getCity(int areaCode)

**parameter:**

areaCode : 시/군/구를 조회하고자 하는 광역시/도의 지역 코드.

**Return:**

areaCode에 해당하는 광역시/도의 시/군/구의 City 배열.

**Functionality:**

City 타입 오브젝트의 배열로 areaCode에 해당하는 광역시/도에 속한 시/군/구의 목록을 반환한다.

## String[] getCityName(int areaCode)

**parameter:**

areaCode : 시/군/구를 조회하고자 하는 광역시/도의 지역 코드.

**Return:**

areaCode에 해당하는 광역시/도의 시/군/구의 이름이 들어간 String 배열.

**Functionality:**

areaCode에 해당하는 광역시/도에 속한 시/군/구의 이름 목록을 String 배열로 반환한다.

## int getMetroCode(int position)

**parameter:**

position : getMetroName()이나 getMetro() 기준으로 광역시/도의 인덱스 번호.

**Return:**

position 위치에 있는 광역시/도의 areaCode 정보.

**Funtionality:**

Spinner 등에서 이벤트를 받아올 때, 몇 번째를 선택했나에 관한 정보로 areaCode를 확인할 수 있게 해 준다.