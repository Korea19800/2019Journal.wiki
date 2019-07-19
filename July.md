## My July Journal 


## Markdown grammar>> 제목
여기는 본문 

* 리스트1
* 리스트2

>여기는 인용문입니다

...
public class HelloWorld {

	public static void main(String[]args) {

		
		System.out.println("HelloWorld!");
		System.out.print("BYE SUNGHYUN");
		System.out.print("  KangJin!!");
		// Learn Speedy!! There is Not Enough Time!!
		
	}
			 
...

## Github upload하는 법

* 0. team -> share project들가서 repository 만들기
* 1. commit :  commit으로 eclipse에 save
* 2. push   :  push로 github에 전송
* 3. modification : git staging에서 변경된거 저장하기!
* 4. 한개의 repositary엔 1개의 project밖에 못 저장하는 듯. 
  >Hello World project 업로드한 후 Beginner파일 올리려하니 두개중 1개가 삭제되고 올라감

## Variable, Constant, Literal
* 1. Variable: data를 save해 놓는 한 공간. 어떤 값을 = 을 통해 불러오느냐에 따라 int num같은 변수의 값이 '변하므로' 변수라고 부름
* 2. Constant: data를 save해 놓는 한 공간. 단, 어떤 값을 1번 저장하면 이후 바꿀 수 없음. Variable이 '='의 의미라면 Constant는 '==' 의 의미
* 3. Literal: 그 자체로 값을 의미 ex> int a=5; 에선 5가 literal, char c='A'; 에선 A가 literal

## 반복문 이용한 구구단
...

                int i=1;
		while(i<10) {
			System.out.println(6*i);
			i++;
		}
		
		System.out.println();
		for(int a=1; a<=9; a++) {
			System.out.println(7*a);
		}
...

* 1. for문 과 while문의 차이점 : while문은 초기형태>> 프로그래머들은 더 간단한 문장 고민> 
원래 while은 int i ,i범위, i++ 부분을 3줄씩이나 차지>>for 문은 for(int i=1;i<=9;i++) >> 3줄짜리를 1줄로 만들어줌! 
 
## Array 기초
...

                


                int[] result= new int[9];
		int[] a= new int[100]; 
		//0.array쓰는 이유: 1000개의 값을 저장하기 위해선 1000개의 변수 필요.>이렇게 여러개 값을 저장해주기 위해선 배열을 사용 
		//1.array의 type정하기 2.[]사용 3. new 꼭 써주기 4.array의 크기 써주기
		
		a[0]=50; //array a의 1번째에 50이라는 값을 넣겠다.
		a[10]=100;
		
		int[] b=new int[] {1,4,6,8};int[] c= {1,2,5,7}; // b나 c 둘의 형태 둘다 상관x
		System.out.println(b[2]);
		System.out.println(b[0]+c[1]);
		int z= b[3]; // z라는 변수에 배열의 값 꺼낼수도 있음.
		
* 1. Array에 for문을 이용해 값을 채워넣을 수 있음. 
>  ex> Q: int []a= new int [100] 인 array a에 1-100까지 넣을려면?
* 2. 마찬가지로 for를 통해 array의 값을 꺼낼 수 있음!! 
* 3. **For과 Array는 형제!!**

...

## Variable Scope
...




             public class FreeWriting {
	     public static void main(String[]args) {
		           //variable scope 공부!!
		           int num=50;
		 }
	     public static void fail() {
		int num=100;
	         }  
                

               for(int i=0;i<iarray.length;i++) {
			iarray[i]=i+1;
			
		}
				
		for(int i=0;i<iarray.length;i++) {
			 
		}
		


 
                 // >> 정리 1. Variable은 Scope이 있는데 {} 안에서 int num을 정의를 내리면 {}안에서만 영향을 줌
	         //        2. 따라서 위와 같이 main과 main밖의 method에서 variable정의 내리면 이름은 num으로 같지만 값이 다른걸                           볼 수 있음!!
                 //        3.위에 i가 2번 나와도 문제없는 이유: 변수는 선언될때 생성되었다가 해당 블록이 끝날때 소멸된다. 따라서
                             첫번째 for구문 {}이후 i가 소멸되므로 i 또 써도 문제x
}




...
