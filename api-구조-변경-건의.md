기존에는 나랩에서 했던 것과 같이 한 api당 한 파일 그리고 파일 이름을 use~ 로 시작하게 작명해두었습니다. 

→ 한 파일에 해당 API에 관련된 query와 request, response type만이 존재하므로 확인하기 편했던 경험이 있었기 때문

그런데, 나랩이랑 달리 API가 다양하고, 한 도메인에 관해 get, put, delete 요청들이 다른 파일에 위치하게되다보니 복잡함을 느꼈습니다.  
(ex, product 리스트 가져오기, 수정하기, 삭제하기 등)

→ 한 도메인에 대해서는 모두 한 파일에 작성하는건 어떨까? 라는 생각이 들어 아래와 같이 apis 구조를 변경하면 어떨까 하는 생각이 들었습니다. 
아래와 같이 바꾸는건 어떨까요? 

### 기존

```
📦apis
 ┣ 📂auctions
 ┃ ┣ 📜useGetHistory.ts
 ┃ ┣ 📜useGetMyProduct.ts
 ┃ ┣ 📜useGetProducts.ts
 ┃ ┣ 📜useProduct.ts
 ┃ ┗ 📜useRegisterProduct.ts
 ┣ 📂gotcha
 ┃ ┗ 📜useGotcha.ts
 ┣ 📂persona
 ┃ ┗ 📜useChangePersonaVisible.ts
 ┣ 📂user
 ┃ ┣ 📜getUsedCoupons.ts
 ┃ ┣ 📜useGetAllPets.ts
 ┃ ┣ 📜useGetUser.ts
 ┃ ┗ 📜useUseCoupons.ts
 ┣ 📜QueryClientProvider.tsx
 ┣ 📜index.ts
 ┣ 📜interceptor.ts
 ┗ 📜render.ts
```

### 변경후

```
📦apis
 ┣ 📂auctions
 ┃ ┣ 📜history.ts
 ┃ ┣ 📜my-product.ts
 ┃ ┣ 📜product.ts
 ┣ 📂gotcha
 ┃ ┗ 📜gotcha.ts
 ┣ 📂persona
 ┃ ┗ 📜persona.ts
 ┣ 📂user
 ┃ ┣ 📜coupons.ts
 ┃ ┣ 📜pet.ts
 ┃ ┣ 📜user.ts
 ┣ 📜QueryClientProvider.tsx
 ┣ 📜index.ts
 ┣ 📜interceptor.ts
 ┗ 📜render.ts
```