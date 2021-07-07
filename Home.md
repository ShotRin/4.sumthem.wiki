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

### 단축키
- Ctrl + Shift + F : 자동 정렬