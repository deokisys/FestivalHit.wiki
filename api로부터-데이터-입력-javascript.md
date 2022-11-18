# api의 데이터를 db에 저장하기

- api를 직접 사용해도 되지만, 아무래도 호출의 한계가 있기때문에 자체적인 db에 저장하는 방식을 선택
- api마다 고유의 id값이 있다면 db에서 해당 데이터의 유무를 통해 중복을 방지하고 매번 새로운 데이터를 저장하는것이 가능

- javascript를 이용하여 api로부터 데이터를 받고 현재 서버의 db에 저장하는방식으로 진행


## javascript로 구현
- 전체적인 로직은 아래와 같다.
   - api로 부터 최신 데이터 가져오기
   - 현재 db에 해당 데이터가 존재하는지 확인
   - 만약 db에 없는 데이터라면 db에 저장

```javascript
async godata(){
      const toDay = new Date();
      const year = toDay.getFullYear();
      const month = toDay.getMonth() + 1;
      const date = toDay.getDate();
      //현재 날짜를 기준으로 진행
      let today = `${year}${month}${date}`; 
      let url = `https://apis.data.go.kr/B551011/KorService/searchFestival?serviceKey=서비스키&numOfRows=10000000&pageNo=1&MobileOS=ETC&MobileApp=AppTest&_type=json&listYN=Y&arrange=C&eventStartDate=${today}`
      let res = await axios.get(url)
      let datas = res.data.response.body.items.item;

      datas.forEach(async (ele)=>{
        //주소가 존재하는것 addr1이 존재하는것만 사용
        if(ele.addr1==="") return;

        console.log("db에서 확인하기")
        let checkEle = await axios.get(`http://localhost:80/festival/${ele.contentid}`)
        console.log(checkEle.data)

        if(!checkEle.data.festival){
          //현재 db에 없는 축제
          console.log("추가 정보 - 상세 정보 가져오기")
          let detailEle = await axios({
            method:"get",
            url:`https://apis.data.go.kr/B551011/KorService/detailCommon?serviceKey=서비스키&MobileOS=ETC&MobileApp=AppTest&_type=json&contentId=${ele.contentid}&contentTypeId=15&defaultYN=Y&firstImageYN=Y&areacodeYN=Y&catcodeYN=Y&addrinfoYN=Y&mapinfoYN=Y&overviewYN=Y`
          })
          let detail = detailEle.data.response.body.items.item[0]

          console.log("db에 등록")

          let fData = {
            festivalId:ele.contentid,
            festivalName:ele.title,
            festivalContent:detail.overview,//추가정보
            startDate:ele.eventstartdate,
            endDate:ele.eventenddate,
            phoneNumber:ele.tel,
            homepage:detail.homepage,//추가정보
            lat:ele.mapx,
            lng:ele.mapy,
            address:ele.addr1,
            originImage:ele.firstimage,
            thumbnailImage:ele.firstimage2,
            orgName:detail.telname//추가 정보
          }
           //db에 새로운 데이터 입력
          await axios({
            method:"post",
            url:"http://localhost:80/festival",
            data:fData
          }).then(ele=>{
            console.log(ele)
          })

        }else{
          //현재 db에 있는 정보
        }
      })
    }
```

