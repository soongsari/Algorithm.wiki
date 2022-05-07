파이썬으로 알고리즘을 해결하는 연습을 진행합니다.



파이썬에서 변수 입력받기

​

1) 입력 :  8 3

n, k = map(int, input().split())  #  int 2개 스페이스바로 나눠 입력 받기

​

2) 입력 : 02345

data = input()                              # 입력 한개 받기

​

3) 입력 :

5

1 2 3 2 2

​

n = int(input())

data = list(map(int, input().split()))

data.sort() # 오름차순 정렬

data.sort( reverse=True ) #내림차순 정렬

​

자바에서 변수 입력받기

​

1) 입력 :  8 3

Scanner sc = new Scanner(System.in);   // int 2개 스페이스바로 나눠 입력 받기

int n = sc.nextInt();

int k = sc.nextInt();

​

2) 입력 : 02345

Scanner sc = new Scanner(System.in);

String str = sc.next();  // 문자 입력 한개 받기

​

3) 입력 :

5

1 2 3 2 2

​

import java.util.*;

​

ArrayList<Integer> arrayList = new ArrayList<>();

​

Scanner sc = new Scanner(System.in);   

int n = sc.nextInt();

​

for(int i=0; i < n; i++) {

       arrayList.add(sc.nextInt());

}

Collections.sort(arrayList); // 오름차순 정렬

​

​

​

파이썬에서 출력

print(result)

​

​

자바에서 출력

System.out.println(result)