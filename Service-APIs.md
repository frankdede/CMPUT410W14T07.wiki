APIs:
1. url: '/'
   methods: GET,POST
   content: Main page. Allowed user to login, view as guest or register
   Return:  redirect to login function 
2. url: '/<aid>'
   methods: GET, POST
   content: If user is login, show a header of message box ,username and logout button
   Return: redirect to header.html
3. url: '/<aid>/profile'
   methods: GET
   content: author's profile page(username, nickname, birthday,etc)
   Return: render profile.html
4. url: '/<aid>/profile/image/<imagename>'
   methods: GET
   content: author's profile image
   Return: author's profile image from upload_folder in service
5. url: '/<aid>/profile.json'
   methods: GET
   content: author's profile in json format
   Return: redirect to root page('/')
6. url: '/<aid>/profile/change'
   methods: POST
   content: redirect to root page('/') or change author profile page
   Return: redirect to root page('/') if not logged in; redirect to change profile page if logged in
7. url: '/<aid>/admin'
   methods: POST
   content:  direct to admin page,and render the html,first we need to check session whether the
             admin_modal in session and aid is equal to value in admin_modal. 
   Return: if the two condition arrives then continue to admin_view_post.html/admin.html, otherwise return 404
8. url: '/<aid>/admin/delete/author'
   methods: GET
   content:  to delete the author in admin modal, first check the admin conditions,
             and get the argument
   Return:   return 404 if not in admin_model or keyerror, otherwise return response
9. url: '/<aid>/admin/delete/post'
   methods: GET
   content: delete the post in admin modal,first it will check the conditions of admin modal
   Return: return 404 if not in admin_model or keyerror, otherwise return respons
10. url: '/<aid>/admin/author/approve'
    methods: GET
    content: approve application from authors in waiting list in admin modal
    Return: return 404 if not in admin_model or keyerror, otherwise return respons
11. url: '/<aid>/admin/author/deny'
    methods: GET
    content: deny application in admin
    Return: return 404 if not in admin_model or keyerror, otherwise return respons
12. url: '/<aid>/admin/view/post'
    methods: GET
    content: get all post by author id in admin mode
    Return: return 404 if not in admin_model or keyerror, otherwise return posts
13. url: '/<aid>/admin/view/circle'
    methods: GET
    content: get all friendships by author id in admin mode
    Return: return 404 if not in admin_model or keyerror, otherwise return friend list
14. url: '/<aid>/admin/view/tmp_author'
    methods: GET
    content: get all authors that haven't been approve by admin
    Return: return 404 if not in admin_model or keyerror, otherwise return response
15. url: '/<aid>/admin/manage/<otheraid>'
    methods: POST
    content: update a specific author profile in admin
    Return: return 404 if not in admin_model or keyerror, otherwise return the specific author id 
    to change profile
16. url: '/<aid>/admin/global_setting/signup_policy'
    methods: GET
    content: adjust the forum is open register to public or not
    Return: return 404 if not in admin_model or keyerror, otherwise return a response
17. url: '/ajax/aid'
    methods: Not specific
    content: redirect to login function or return the session id.
    Return: return to login function if not logged in; return the logged id if logged in.
18. url: '/ajax/author_name'
    methods: Not specific
    content: redirect to login function or return the username
    Return: return to login function if not logged in; return username if logged in.
19. url: '/login'
    methods: GET, POST
    content: Let local or remote author login.
    Return: return reponse and 200 if login false; return admin id if user is admin; return header.html
    (github mode) if user log in though github.
20. url: '/register'
    methods: PUT,POST
    content: Let new user register
    Return: return reponse if register false; redirect to root('/') if log in success
21. url: '/<aid>/recommended_authorlist.json'
    methods: GET
    content: get recommended author by author id
    Return: redirect to root('/') if not log in,otherwise return a list of recommended author
22. url: '/<aid>/author/search'
    methods: GET
    content: search author by author id
    Return: redirect to root('/') if keyerror or not logged in; return the result if keyword is not none.
23. url: '/<aid>/authorlist.json'
    methods: GET
    content: Get all author by author id
    return: redirect to root('/') if not logged in, otherwise return all author id
24. url: '/<aid>/circlelist.json'
    methods: GET
    content: get the friendship list by author id
    return: redirect to root('/') if not logged in, otherwise return all friendship by author id
25. url: '/<aid>/circle'
    methods: GET
    content: jump to view friendship modal
    return: redirect to root('/') if not logged in, otherwise redirect to view_circles_modal.html
26. url: '/<aid>/circle/delete'
    methods: GET
    content: delete friends by author id
    return: redirect to root('/') if not logged in or keyerror,otherwise return a response
27. url: '/<aid>/messages.json'
    methods: GET
    content: get all request messages by author id
    return: return 404 if not logged in,otherwise return a json string of all requests by author id
28. url: '/logout'
    methods: Not specific
    content: logout of current user
    return: logout and redirect to login function
29. url: '/<aid>/author/request'
    methods: GET
    content: send add friend requests to author
    return: return 404 if not logged in; redirect to aid function if keyerror; return 200 if ok; return 409 if existed;
30. url: '/<recipientAid>/author/request/accept'
    methods: GET
    content:
31. url: '/<aid>/author/request/deny'
32. url: '/author/<authorName>'
33. url: '/<aid>/pull/'
34. url: '/markdown'
35. url: '/author/<aid>/posts/comments/'
36. url: '/<aid>/<pid>/upload'
37. url: '/<aid>/<pid>/image/view'
38. url: '/<authorName>/post'
39. url: '/<authorName>/post/getPermissionList/'
40. url: '/author/<aid>/posts/<pid>/comments/'
41. url: '/author/<aid>/posts/<pid>/comments/'
42. 