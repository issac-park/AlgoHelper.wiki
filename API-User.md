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
- **URL**  

  /users/

- **Method**  

  `POST`

- URL Params
  
  `None`


- **Data Params**  
  `googleid=[string] access_token=[string] nickname=[string]`
 
- **Success Response**:
  - Code: 201 CREATED

    Content:
    ```    
    { 
      "user": {
        "id": User id,
        "nickname": [string] nickname,
        "description": [string] User description
        "created_at": [string(datetime)],
      }
      "access_token": [string]
    }
    ``` 

- **Error Response**

  - invalid google token  
    Code: 400 BAD REQUEST
  - duplicate nickname  
    Code: 400 BAD REQUEST
  - already signed up  
    Code: 400 BAD REQUEST  
    Content: 
    ```
    {
      "message": "User already signed up"
    }
    ```
- **Sample Call**:
- **Notes**: 


## sign in
- **URL**  

  /users/signin/

- **Method**  

  `PUT`

- URL Params
  
  `None`


- **Data Params**  
  `googleid=[string] access_token=[string]`
 
- **Success Response**:
  - Code: 200 OK

    Content:
    ```
    {
      "user": {
        "id":
        "nickname":
        "description":
        "created_at":
      }
      "access_token": 
    }
    ```

- **Error Response**
- **Sample Call**:
- **Notes**: 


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
  - Code: 200 OK

    Content:
    ```
    {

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