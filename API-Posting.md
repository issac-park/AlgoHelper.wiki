# API Posting
> [GET /main/](https://github.com/pullup-dip-burpee/AlgoHelper/wiki/API-Posting#read-main-page) : 메인 페이지  

> [POST /postings/](https://github.com/pullup-dip-burpee/AlgoHelper/wiki/API-Posting#create-posting) : 글쓰기    
> [PUT /postings/{posting_id}/](https://github.com/pullup-dip-burpee/AlgoHelper/wiki/API-Posting#update-posting) : 글 수정    
> [DELETE /postings/{posting_id}/](https://github.com/pullup-dip-burpee/AlgoHelper/wiki/API-Posting#delete-posting) : 글 삭제    
> [GET /postings/](https://github.com/pullup-dip-burpee/AlgoHelper/wiki/API-Posting#read-posting) : 전체 글 목록  
> [GET /postings/{posting_id}/](https://github.com/pullup-dip-burpee/AlgoHelper/wiki/API-Posting#read-posting) : 글 읽기  

> [GET /categories/](https://github.com/pullup-dip-burpee/AlgoHelper/wiki/API-Posting#read-main) : 카테고리(스택, 큐, ,...) 페이지  -카테고리들의 모음   
> [GET /categories/{category_id}/](https://github.com/pullup-dip-burpee/AlgoHelper/wiki/API-Posting#read-main) : 카테고리(스택, 큐, ,...) 개별 페이지  

> [GET /categories/{category_id}/tutorial/](https://github.com/pullup-dip-burpee/AlgoHelper/wiki/API-Posting#read-tutorial) : 튜토리얼 페이지 리스트    
> [GET /categories/{category_id}/tutorial/backgrounds/](https://github.com/pullup-dip-burpee/AlgoHelper/wiki/API-Posting#read-tutorial-one) : 튜토리얼 배경지식 부분 읽기  
> [GET /categories/{category_id}/tutorial/problems/{problem_id}/](https://github.com/pullup-dip-burpee/AlgoHelper/wiki/API-Posting#read-tutorial-one) : 튜토리얼 문제 읽기  

> [GET /categories/{category_id}/problems/](https://github.com/pullup-dip-burpee/AlgoHelper/wiki/API-Posting#read-tutorial-one) : 튜토리얼 페이지 읽기  
> [GET /categories/{category_id}/problems/{problem_id}/](https://github.com/pullup-dip-burpee/AlgoHelper/wiki/API-Posting#read-tutorial-one) : 튜토리얼 페이지 읽기

---

## read main page
메인 페이지 보기

---

## create posting
글쓰기
- **URL**  

  /postings/

- **Method**  

  `POST`

- URL Params
  
  `None`


- **Data Params**  
  `ref_site`: ChoiceField  
  `ref_problem`: String - 가령 백준이면 www.acmicpc.net/{ref_problem}/ 해서 response가 404가 아닐 시 OK  
  `category`: ChoiceField (문제 카테고리)

  `language`: ChoiceField (사용한 언어 / )

  `tags`: 기타 태그

  `content_title`: String (글 제목)
  
  `content_background`: String (문제 배경지식, Nullable)
  
  `content_main`: String (본문) 
  
  `content_references`: String(Nullable)
   
- **Success Response**:
  - Code: 200

    Content:
```    
{ 
  id: 글 id
  ref_site: Foreign_key 레퍼런스하는 사이트 
  ref_problem_number: Foreign_key 레퍼런스하는 문제
  writer: Foreign_key { User... },
  category:
  language: 
  tags:
  content: {
    title: String
    background: String
    main_content: String
    references: String
  }
  created_at: DateTime
  updated_at: DateTime
}
``` 
- **Error Response**
- **Sample Call**:
- **Notes**: 


## update posting
글 수정
- **URL**  

  /postings/{posting_id}/

- **Method**  

  `PUT`

- URL Params

- **Data Params**
  
  `background`  
  `main_content`  
  `references`  

- **Success Response**:
  - Code: 200

    Content:
```
{ 
  id: 글 id
  ref_site: Foreign_key 레퍼런스하는 사이트 ref_problem_number: Foreign_key 레퍼런스하는 문제
  writer: Foreign_key { User... },
  category:
  language: 
  tags:
  content: {
    title: String
    background: String
    main_content: String
    references: String
  }
  created_at: DateTime
  updated_at: DateTime
  views: Integer
  upvotes: Integer
  downvotes: Integer
  replies: [
    reply 1: {... }, 
  ]
}
``` 
- **Error Response**
- **Sample Call**:
- **Notes**: 


## read posting
글 읽기
- **URL**  

  /postings/{posting_id}/

- **Method**  

  `GET`

- **URL Params**
filter 기능을 위해 필요. 

  `order`:["oldest", "recent", "most_upvote"]. 오래된 순 / 최근 순/ 추천수 순

  `query` - 이름으로 글감 검색할 때 사용.

  `cursor`, `pageSize` - scroll 기능 혹은 pagination 사용할 때? 있어야 할지 잘 모르겠음. 

- **Data Params**
  
  `None`

- **Success Response**:
  - Code: 200

    Content:
```
{ 
  id: 글 id
  ref_site: Foreign_key 레퍼런스하는 사이트 ref_problem_number: Foreign_key 레퍼런스하는 문제
  writer: Foreign_key { User... },
  category:
  language: 
  tags:
  content: {
    title: String
    background: String
    main_content: String
    references: String
  }
  created_at: DateTime
  updated_at: DateTime
  views: Integer
  upvotes: Integer
  downvotes: Integer
  replies: [
    reply 1: {... }, 
  ]
}
``` 
- **Error Response**
- **Sample Call**:
- **Notes**: 