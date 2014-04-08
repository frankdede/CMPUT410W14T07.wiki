APIs:<br>
1. url: '/'<br>
   methods: GET,POST<br>
   content: Main page. Allowed user to login, view as guest or register<br>
   Return:  redirect to login function <br>
2. url: '/<aid>'<br>
   methods: GET, POST<br>
   content: If user is login, show a header of message box ,username and logout button<br>
   Return: redirect to header.html<br>
3. url: '/<aid>/profile'<br>
   methods: GET<br>
   content: author's profile page(username, nickname, birthday,etc)<br>
   Return: render profile.html<br>
4. url: '/<aid>/profile/image/<imagename>'<br>
   methods: GET<br>
   content: author's profile image<br>
   Return: author's profile image from upload_folder in service<br>
5. url: '/<aid>/profile.json'<br>
   methods: GET<br>
   content: author's profile in json format<br>
   Return: redirect to root page('/')<br>
6. url: '/<aid>/profile/change'<br>
   methods: POST<br>
   content: redirect to root page('/') or change author profile page<br>
   Return: redirect to root page('/') if not logged in; redirect to change profile page if logged in<br>
7. url: '/<aid>/admin'<br>
   methods: POST<br>
   content:  direct to admin page,and render the html,first we need to check session whether the
             admin_modal in session and aid is equal to value in admin_modal. <br>
   Return: if the two condition arrives then continue to admin_view_post.html/admin.html, otherwise return 404<br>
8. url: '/<aid>/admin/delete/author'<br>
   methods: GET<br>
   content:  to delete the author in admin modal, first check the admin conditions,
             and get the argument<br>
   Return:   return 404 if not in admin_model or keyerror, otherwise return response<br>
9. url: '/<aid>/admin/delete/post'<br>
   methods: GET<br>
   content: delete the post in admin modal,first it will check the conditions of admin modal<br>
   Return: return 404 if not in admin_model or keyerror, otherwise return respons<br>
10. url: '/<aid>/admin/author/approve'<br>
    methods: GET<br>
    content: approve application from authors in waiting list in admin modal<br>
    Return: return 404 if not in admin_model or keyerror, otherwise return respons<br>
11. url: '/<aid>/admin/author/deny'<br>
    methods: GET<br>
    content: deny application in admin<br>
    Return: return 404 if not in admin_model or keyerror, otherwise return respons<br>
12. url: '/<aid>/admin/view/post'<br>
    methods: GET<br>
    content: get all post by author id in admin mode<br>
    Return: return 404 if not in admin_model or keyerror, otherwise return posts<br>
13. url: '/<aid>/admin/view/circle'<br>
    methods: GET<br>
    content: get all friendships by author id in admin mode<br>
    Return: return 404 if not in admin_model or keyerror, otherwise return friend list<br>
14. url: '/<aid>/admin/view/tmp_author'<br>
    methods: GET<br>
    content: get all authors that haven't been approve by admin<br>
    Return: return 404 if not in admin_model or keyerror, otherwise return response<br>
15. url: '/<aid>/admin/manage/<otheraid>'<br>
    methods: POST<br>
    content: update a specific author profile in admin<br>
    Return: return 404 if not in admin_model or keyerror, otherwise return the specific author id 
    to change profile<br>
16. url: '/<aid>/admin/global_setting/signup_policy'<br>
    methods: GET<br>
    content: adjust the forum is open register to public or not<br>
    Return: return 404 if not in admin_model or keyerror, otherwise return a response<br>
17. url: '/ajax/aid'<br>
    methods: Not specific<br>
    content: redirect to login function or return the session id.<br>
    Return: return to login function if not logged in; return the logged id if logged in.<br>
18. url: '/ajax/author_name'<br>
    methods: Not specific<br>
    content: redirect to login function or return the username<br>
    Return: return to login function if not logged in; return username if logged in.<br>
19. url: '/login'<br>
    methods: GET, POST<br>
    content: Let local or remote author login.<br>
    Return: return reponse and 200 if login false; return admin id if user is admin; return header.html
    (github mode) if user log in though github.<br>
20. url: '/register'<br>
    methods: PUT,POST<br>
    content: Let new user register<br>
    Return: return reponse if register false; redirect to root('/') if log in success<br>
21. url: '/<aid>/recommended_authorlist.json'<br>
    methods: GET<br>
    content: get recommended author by author id<br>
    Return: redirect to root('/') if not log in,otherwise return a list of recommended author<br>
22. url: '/<aid>/author/search'<br>
    methods: GET<br>
    content: search author by author id<br>
    Return: redirect to root('/') if keyerror or not logged in; return the result if keyword is not none.<br>
23. url: '/<aid>/authorlist.json'<br>
    methods: GET<br>
    content: Get all author by author id<br>
    return: redirect to root('/') if not logged in, otherwise return all author id<br>
24. url: '/<aid>/circlelist.json'<br>
    methods: GET<br>
    content: get the friendship list by author id<br>
    return: redirect to root('/') if not logged in, otherwise return all friendship by author id<br>
25. url: '/<aid>/circle'<br>
    methods: GET<br>
    content: jump to view friendship modal<br>
    return: redirect to root('/') if not logged in, otherwise redirect to view_circles_modal.html<br>
26. url: '/<aid>/circle/delete'<br>
    methods: GET<br>
    content: delete friends by author id<br>
    return: redirect to root('/') if not logged in or keyerror,otherwise return a response<br>
27. url: '/<aid>/messages.json'<br>
    methods: GET<br>
    content: get all request messages by author id<br>
    return: return 404 if not logged in,otherwise return a json string of all requests by author id<br>
28. url: '/logout'<br>
    methods: Not specific<br>
    content: logout of current user<br>
    return: logout and redirect to login function<br>
29. url: '/<aid>/author/request'<br>
    methods: GET<br>
    content: send add friend requests to author<br>
    return: return 404 if not logged in; redirect to aid function if keyerror; return 200 if ok; return 409 if existed;<br>
30. url: '/<recipientAid>/author/request/accept'<br>
    methods: GET<br>
    content:<br>
31. url: '/<aid>/author/request/deny'<br>
32. url: '/author/<authorName>'<br>
33. url: '/<aid>/pull/'<br>
34. url: '/markdown'<br>
35. url: '/author/<aid>/posts/comments/'<br>
36. url: '/<aid>/<pid>/upload'<br>
37. url: '/<aid>/<pid>/image/view'<br>
38. url: '/<authorName>/post'<br>
39. url: '/<authorName>/post/getPermissionList/'<br>
40. url: '/author/<aid>/posts/<pid>/comments/'<br>
41. url: '/author/<aid>/posts/<pid>/comments/'<br>
42. url: '/<authorName>/github/notification'<br>
43. url: '/github/callback'<br>
44. url: '/<aid>/pull/mypost'<br>
45. url: '/<authorName>/mypost'<br>
46. url: '/<authorName>/mypost/delete/<pid>'<br>
47. url: '/friendrequest'<br>
48. url: '/service/posts'<br>
49. url: '/global/authors'<br>
50. url: '/permission/image/<imagename>'<br>
51. url: '/<authorName>/postpermission/<pid>'<br>