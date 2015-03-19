
## Preface
1. Link : http://bartoszmilewski.com/2014/10/28/category-theory-for-programmers-the-preface/
1. category를 공부해보자고 하는 이유
  1. category는 프로그래머들에게 아이디어의 창고야
  1. category theory는 프로그래머들에게 잘 맞아, 스터럭쳐를 다루기 때문이지
     composition은 카테고리 이론의 근본 중 하나인데, 프로그래밍에서도 그러하다.
  1. 난 수학자가 아니고 물리학자라서 잘 설명할 수 있을 것 같아.
1. 카테고리 이론 없이도 난 잘살았는데 꼭 해야하나?
  1. 요새 트랜드가 functional이야 많은 프로그램 언어에 그 개념이 들어가고 있어 세상의 변화를 따라잡아야해
  1. functional programming은 multicore의 이득을 챙길 수 있는 굉장히 좋은 방법이야
  1. 우리가 수학이 충분히 발달되지 않은 예전에 지은 멋지고 웅장한 고딕양식의 성당을 지은 것을 보면서 놀라워하는 것처럼
     (그리고, 그 중에는 결국 완성하지 못하고 완성 못한 성당들도 있지)
     미래에는 우리 프로그래머들이 빈약한 이론적 바탕 위에 OS, web server, internet infrastructure 같은 것을
     만들었다는 것을 놀라워하게 될꺼야.

## Category: The Essence of Composition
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


## Types and Functions

#### Who Needs Types?