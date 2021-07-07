## 코드 분석

```
package sumit;

import java.util.Scanner;

public class sumtwo {
	public static void main(String[] args) {
1		Scanner scanner = new Scanner(System.in);

		System.out.println("두 수를 입력하세요.");
		String value = scanner.nextLine();
		String[] splitva = value.split(" ");
		int one = Integer.parseInt(splitva[0]);
		int two = Integer.parseInt(splitva[1]);
		System.out.println("두 수의 합은 "+(one+two)+"입니다.");
	}
}
```

- string형 변수 = (scanner형 변수).nextLine() : string형 변수에 1번 줄에서 입력한 값을 저장함
- string형 배열 = (string형 변수).split(무엇을 기준으로 나눌지에 대한 string) : 뒤 string변수를 기준으로 나누어 순차대로 배열에 저장한다.
- Integer.parseInt(string형 변수) : string형 변수를 int형으로 변환시킨다.

## 궁금증
- next와 nextLine의 차이
next는 공백까지 입력 받음
nextLine은 엔터를 칠 때까지 전체 문자열 받음

### 단축키
- Ctrl + Shift + F : 자동 정렬

### 생길 수 있는 오류
https://allg.tistory.com/17 - nextInt 사용 후 nextLine을 사용하였을 때 오류
nextInt()메소드를 실행 할 때 20을 콘솔에 입력하고 엔터를 누를때 20을 리턴시켰지만 Enter값은 그대로 남아있다. nextLine() 메소드는 Enter값을 기준으로 메소드를 종료시키기 때문에 nextLine()메소드가 실행될 때 남아있는 Enter값을 그대로 읽어 바로 종료된 것이다.
출처: https://deftkang.tistory.com/55 [deftkang의 IT 블로그]