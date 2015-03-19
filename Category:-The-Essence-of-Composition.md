#### Category Theory In Math 
1. Category 구성요소
  1. Object
  1. Arrow (or Morphism)
1. Category의 조건
  1. Id morphism 이 있어야 한다.
  1. morphism의 composition은 associative하다.
  1. A->B, B->C가 존재하면 A->C도 존재해야 한다.

#### Arrows as Functions
arraow(morphism)를 function이라고 해보자.
```
f :: A -> B 
g :: B -> C
```
와 같은 함수 f, g가 있고 f와 g를 합성한 함수 h가 있으면 h는  
```
h :: A -> C
```
일 것이다.
수학에서는 g∘f 로 표기한다. (right to left order of composition)  


#### Properties of Composition
1. Composition is associative
```
  h∘(g∘f) = (h∘g)∘f = h∘g∘f
```
2. 모든 object에 대해 id morphism이 있어야 한다. 
  id morphism은 object A와 B에 대한 id morphism을 각각 idA, idB라고 하고, A에서 B로 가는 f가 있다고 하면 아래 조건을 만족해야 한다.
```
  f∘idA = f
  idB∘f = f
```

### Composition is the Essence of Programming
프로그래밍은 무엇인가? 컴퓨터에게 무엇을 할지 말하는 것이다.   
EAX 레지스터에의 값에 x 메모리의 값을 더하고 같은.. 하지만 어셈블리로 프로그래밍할 때 조차도 우리가 작성하는 instruction은 더 의미있는 어떤 표현을 사용한다.  
우리는 non-trivial한 문제를 다룬다(만약 trivial 하다면, 컴퓨터의 도움을 받을 필요가 없다.).
우리가 문제를 푸는 방법은 어떠한가? 큰 문제를 작은 문제로 나누고, 만약 아직도 여전이 풀기에 큰 문제라면 더 작은 문제로 나누고, 그런식을 계속한다.  
마침내 충분히 작아진 문제를 풀는 것, 이것이 프로그래밍의 본질이다.  
작게 나누어서 푼 문제를 다시 큰 문제에 대한 해로 합칠 수 없다면, 나누는 과정은 무의미하다.

Decomposition과 recomposition은 인간이 한 번에 다룰 수 있는 개념의 개수가 한정적이기 때문에 오는 제약이다.  
인간은 한번에 7개 +- 2개 정도를 한번에 다룰 수 있다고 한다.
