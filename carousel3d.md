# carousel 3d문제점

## carousel 3d
- carousel 3d는 메인페이지에서 사용되며 현재 진행중인 축제를 표시하는데 사용하였다.
- 3d형태로 만들어진 carousel을 컴포넌트로 사용이 가능하며 이쁘다.
- [공식 페이지](https://wlada.github.io/vue-carousel-3d/)


## 문제점
- [비동기 문제확인](https://codesandbox.io/s/4jvnmz2n27)
- 위의 코드를 실행해서 보면 단순 setimeout으로 데이터를 비동기로 받아오는데 받아온 데이터를 렌더링 하지 않고 있다.
- 첫페이지가 빈것으로 진행되는것으로 보인다.


## 해결
- 해당 carousel부분을 v-if로 감싼다.
- v-if에는 carousel로 출력하고 싶은 데이터의 길이가 0보다 커지면 해당 carousel 컴포넌트가 랜더링 되도록 하였다.

```js
<div v-if="festivals.length"> //이부분이 핵심
   <carousel-3d> 
      <slide v-for="(ele, i) in festivals" :index="i" :key="i">
        <festival-card :festivalInfo="ele"></festival-card>
      </slide>                        
   </carousel-3d>
</div>
```
- carousel-3d가 데이터가 동적으로 변화하면 그러한 변화를 빠르게 잡지 못하는 문제가 있다.
- 이를 위해 데이터가 전부 받기 전엔 v-if를 이용해 랜더링을 멈추게 하고, 다 받았을때 v-if를 통해 해당 carousel이 변화된 값을 바로 랜더링 되도록 하였다.

 ## 코드 보기
- [코드](https://lab.ssafy.com/sjb378/finalfestival/-/commit/aa8ed4f27dc82e2d5ad91efaadc4a86de5f6523e)