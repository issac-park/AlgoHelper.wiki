> [POST /users/](https://github.com/pullup-dip-burpee/AlgoHelper/wiki/API-User#sign-up) 회원가입   
> [PUT /users/login/](https://github.com/pullup-dip-burpee/AlgoHelper/wiki/API-User#sign-in) 로그인   
> [GET /users/me/](https://github.com/pullup-dip-burpee/AlgoHelper/wiki/API-User#read-my-profile) 유저 프로필 (+ 방명록)(본인만 가능)  
> [GET /users/{user_id}/](https://github.com/pullup-dip-burpee/AlgoHelper/wiki/API-User#read-user-profile) 유저 프로필 (+ 방명록)  
> [PUT /users/me/](https://github.com/pullup-dip-burpee/AlgoHelper/wiki/API-User#update-my-profile) 유저 정보 업데이트(본인만 가능)  
> [GET /users/me/postings/](https://github.com/pullup-dip-burpee/AlgoHelper/wiki/API-User#read-my-postings)   
> [GET /users/me/replies/](https://github.com/pullup-dip-burpee/AlgoHelper/wiki/API-User#read-my-replies)    

- optional
> [POST /users/{user_id}/guestbook/](https://github.com/pullup-dip-burpee/AlgoHelper/wiki/API-User#write-in-guestbook) 방명록에 글 남기기  

## sign up

## sign in

## read my profile
- **URL**  

  /users/me/

- **Method**  

  `GET`

- URL Params
  
  `None`


- **Data Params**  
  `None`
 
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


## read user profile

## update my profile

--- 
- DB

id

password

homepage

email

name

created_at:

last_login_at:

postings(자기가 쓴 글)

replies(자기가 쓴 댓글)

exp(경험치)

tier(티어. 브론즈 - 다이아)
  
profile {profile_image, profile_introduction, status}

- 