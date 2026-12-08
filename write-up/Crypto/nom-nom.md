- solved by @cooku222

RSA에서 e가 작을때 나타나는 취약점을 이용한 문제이다. 

알려진 선형 관계로 하단 암호문에서 공통근 m을 유클리드 호제법으로 계산해 1차식 x-m을 구할 수 있다.

```
f1(x) = x³ - c_flag_inner
f2(x) = (A·x + B)³ - c_flag
```

- Flag: VuwCTF{NomPolynomialNom}
