### 로컬 캐싱 처리를 위해서 cacheStorage를 사용하였습니다. 
1. sick이라는 이름의 캐시를 생성해주었습니다. 

```typescript
  if ('caches' in window) {
    const cacheStorage = await caches.open('sick');
    const cachedResponse = await cacheStorage.match(keyword);
```
2. 검색어인 keyword와 일치하는 항목이 있는지 확인을 하여 일치하는 항목이 존재하는 경우와 존재하지 않는 경우로 분리하여 코드를 구현하였습니다. 
3. 일치하는 항목이 존재하지 않는다면 api 콜을 요청해서 데이터를 받아온 후 받아 온 응답을 저장하였습니다. 
```typescript 
if (!cachedResponse) {
      console.info('calling api');
      const response = await axios.get(`${process.env.REACT_APP_BASE_URL}`, {
        params: {
          q: keyword,
        },
      });
      const store = response.data;
      cacheStorage.put(keyword, new Response(JSON.stringify(store)));
      return store;
    }
```

4. 일치하는 항목이 존재한다면 별도의 api 콜 요청없이 캐시스토리지에 저장되어 있는 항목을 사용하였습니다. 
```typescript
    const cached = await cachedResponse?.json();

    return cached;
  }

```