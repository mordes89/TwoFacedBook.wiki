# Frontend Routes and Components

## Organization for Frontend Components:
- Root
    - App
        - `TopNavbar`
          - `Search`
          - `Tabs` (Home, friends, marketplace, groups, news)
          - `Options` (including Logout)
  
        - `MainPostsFeed`
         
        - `LeftNavSidebar` 
            - `NavLinks` 
      
        
        - `RightNavSidebar`
          - `NavLinks`

----

The following routes will be defined in the `App` Component, and will render the components as the `MainPostsfeed` above. 

## If not logged in:

- `/` 
    - Redirects to `/login`
      - `LoginForm`
      - `CreateAccountForm` (modal)
  
Notes: 
- Login page is is a static page. When not logged in, all content is unavailable. 
- The form to create a new user is a Modal on the login page.
  

## If logged in:
- `TopNavbar` (always showing)
  
- `/`   (exact)
    - Redirects to `/home`

- `/home`
    - `MainPostsfeed`
    - `Input field for posting` 
    - `Side Navbars`

- `/users/:userId`
    - `ProfileBanner`
    - `UserInfo`
    - `Posts`

- `/post`
   - `postText`
      - `Replies`
      
- `/post/video/:videoId`
    - `video`
    - `postText`
        - `Replies`

- `/post/photo/:photoId`
    - `photo`
    - `postText`
        - `Replies`

- `/search/seatchText`
    - `ResultsTab`   
    
- `/settings`
    - `UserInfo` (with edit options) 

## Modals:
- signup 
- post

