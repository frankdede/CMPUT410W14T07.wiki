**APIs:<br>**
**1. url: '/'<br>**
   methods: GET,POST<br>
   content: Main page. Allowed user to login, view as guest or register<br>
   Return:  redirect to login function <br><br>
**2. url: '/aid'<br>**
   methods: GET, POST<br>
   content: If user is login, show a header of message box ,username and logout button<br>
   Return: redirect to header.html<br><br>
**3. url: '/aid/profile'<br>**
   methods: GET<br>
   content: author's profile page(username, nickname, birthday,etc)<br>
   Return: render profile.html<br><br>
**4. url: '/aid/profile/image/imagename'<br>**
   methods: GET<br>
   content: author's profile image<br>
   Return: author's profile image from upload_folder in service<br><br>
**5. url: '/aid/profile.json'<br>**
   methods: GET<br>
   content: author's profile in json format<br>
   Return: redirect to root page('/')<br><br>
**6. url: '/aid/profile/change'<br>**
   methods: POST<br>
   content: redirect to root page('/') or change author profile page<br>
   Return: redirect to root page('/') if not logged in; redirect to change profile page if logged in<br><br>
**7. url: '/aid/admin'<br>**
   methods: POST<br>
   content:  direct to admin page,and render the html,first we need to check session whether the
             admin_modal in session and aid is equal to value in admin_modal. <br>
   Return: if the two condition arrives then continue to admin_view_post.html/admin.html, otherwise return 404<br><br>
**8. url: '/aid/admin/delete/author'<br>**
   methods: GET<br>
   content:  to delete the author in admin modal, first check the admin conditions,
             and get the argument<br>
   Return:   return 404 if not in admin_model or keyerror, otherwise return response<br><br>
**9. url: '/aid/admin/delete/post'<br>**
   methods: GET<br>
   content: delete the post in admin modal,first it will check the conditions of admin modal<br>
   Return: return 404 if not in admin_model or keyerror, otherwise return respons<br><br>
**10. url: '/aid/admin/author/approve'<br>**
    methods: GET<br>
    content: approve application from authors in waiting list in admin modal<br>
    Return: return 404 if not in admin_model or keyerror, otherwise return respons<br><br>
**11. url: '/aid/admin/author/deny'<br>**
    methods: GET<br>
    content: deny application in admin<br>
    Return: return 404 if not in admin_model or keyerror, otherwise return respons<br><br>
**12. url: '/aid/admin/view/post'<br>**
    methods: GET<br>
    content: get all post by author id in admin mode<br>
    Return: return 404 if not in admin_model or keyerror, otherwise return posts<br><br>
**13. url: '/aid/admin/view/circle'<br>**
    methods: GET<br>
    content: get all friendships by author id in admin mode<br>
    Return: return 404 if not in admin_model or keyerror, otherwise return friend list<br><br>
**14. url: '/aid/admin/view/tmp_author'<br>**
    methods: GET<br>
    content: get all authors that haven't been approve by admin<br>
    Return: return 404 if not in admin_model or keyerror, otherwise return response<br><br>
**15. url: '/aid/admin/manage/otheraid'<br>**
    methods: POST<br>
    content: update a specific author profile in admin<br>
    Return: return 404 if not in admin_model or keyerror, otherwise return the specific author id 
    to change profile<br><br>
**16. url: '/aid/admin/global_setting/signup_policy'<br>**
    methods: GET<br>
    content: adjust the forum is open register to public or not<br>
    Return: return 404 if not in admin_model or keyerror, otherwise return a response<br><br>
**17. url: '/ajax/aid'<br>**
    methods: Not specific<br>
    content: redirect to login function or return the session id.<br>
    Return: return to login function if not logged in; return the logged id if logged in.<br><br>
**18. url: '/ajax/author_name'<br>**
    methods: Not specific<br>
    content: redirect to login function or return the username<br>
    Return: return to login function if not logged in; return username if logged in.<br><br>
**19. url: '/login'<br>**
    methods: GET, POST<br>
    content: Let local or remote author login.<br>
    Return: return reponse and 200 if login false; return admin id if user is admin; return header.html
    (github mode) if user log in though github.<br><br>
**20. url: '/register'<br>**
    methods: PUT,POST<br>
    content: Let new user register<br>
    Return: return reponse if register false; redirect to root('/') if log in success<br><br>
**21. url: '/aid/recommended_authorlist.json'<br>**
    methods: GET<br>
    content: get recommended author by author id<br>
    Return: redirect to root('/') if not log in,otherwise return a list of recommended author<br><br>
**22. url: '/aid/author/search'<br>**
    methods: GET<br>
    content: search author by author id<br>
    Return: redirect to root('/') if keyerror or not logged in; return the result if keyword is not none.<br><br>
**23. url: '/aid/authorlist.json'<br>**
    methods: GET<br>
    content: Get all author by author id<br>
    return: redirect to root('/') if not logged in, otherwise return all author id<br><br>
**24. url: '/aid/circlelist.json'<br>**
    methods: GET<br>
    content: get the friendship list by author id<br>
    return: redirect to root('/') if not logged in, otherwise return all friendship by author id<br><br>
**25. url: '/aid/circle'<br>**
    methods: GET<br>
    content: jump to view friendship modal<br>
    return: redirect to root('/') if not logged in, otherwise redirect to view_circles_modal.html<br><br>
**26. url: '/aid/circle/delete'<br>**
    methods: GET<br>
    content: delete friends by author id<br>
    return: redirect to root('/') if not logged in or keyerror,otherwise return a response<br><br>
**27. url: '/aid/messages.json'<br>**
    methods: GET<br>
    content: get all request messages by author id<br>
    return: return 404 if not logged in,otherwise return a json string of all requests by author id<br><br>
**28. url: '/logout'<br>**
    methods: Not specific<br>
    content: logout of current user<br>
    return: logout and redirect to login function<br><br>
**29. url: '/aid/author/request'<br>**
    methods: GET<br>
    content: send add friend requests to author<br>
    return: return 404 if not logged in; redirect to aid function if keyerror; return 200 if ok; return 409 if existed;<br><br>
**30. url: '/recipientAid/author/request/accept'<br>**
    methods: GET<br>
    content: accept friend request by local/remote author<br>
    return: Redirect to aid if KeyError,otherwise return response<br><br>  
**31. url: '/aid/author/request/deny'<br>**
    methods: GET<br>
    content: deny friend request by author id <br>
    return: Redirect to aid if KeyError,otherwise return response<br><br> 
**32. url: '/author/authorName'<br>**
    methods: Not specific<br>
    content: redirect to main html (posts)<br>
    return: Return 404 if not logged in, otherwise return struct.html<br><br>
**33. url: '/aid/pull'<br>**
    methods: Not specific<br>
    content: get post by author id<br>
    return: Return 404 if not logged in, otherwise return 200 and post/None<br><br>
**34. url: '/markdown'<br>**
    methods: GET, POST<br>
    content: main function of send markdown<br>
    return: return the content to a html, then render it to markdown_input.html<br><br>
**35. url: '/author/aid/posts/comments'<br>**
    methods: GET<br>
    content: get comments by author id<br>
    return: return 404 if not logged in, otherwise return all comments by author id<br><br>
**36. url: '/aid/pid/upload'<br>**
    methods: POST<br>
    content: check the file that user upload is value or not. If it is value, upload it to the fold in service<br>
    return: return 404 if not logged in, otherwise return a response<br><br>
**37. url: '/aid/pid/image/view'<br>**
    methods: GET<br>
    content: view the image in post by author id<br>
    return: redirect to the image in directory if logged in, otherwise,return 404<br><br>
**38. url: '/authorName/post'<br>**
    methods: PUT,POST<br>
    content: upload new post to server by author name<br>
    return: return render markdown.html if type is markdown; return json of post if it is text/picture post; otherwise return 404<br><br>
**39. url: '/authorName/post/getPermissionList'<br>**
    methods: GET<br>
    content: Retrive the posting permission information for a specific author by authorName<br>
    return: return 404 if not log in;otherwise return json of permission <br><br>
**40. url: '/author/aid/posts/pid/comments'<br>**
    methods: GET<br>
    content: Get all the comments for a specific post from DB<br>
    return: return 404 if not log in;otherwise return all comments for post <br><br>
**41. url: '/author/aid/posts/pid/comments'<br>**
    methods: PUT,POST<br>
    content: Add a comment for a specific post into DB<br>
    return: return 404 if not log in; return None if result is None; return result and 200 if success<br><br>
**42. url: '/authorName/github/notification'<br>**
    methods: Not specify<br>
    content: get the notification by author name<br>
    return: return a jason of notification of git if success,otherwise return 404<br><br>
**43. url: '/github/callback'<br>**
    methods: Not specify<br>
    content: get authorization from github to our website<br>
    return: update session and redirect to login function<br><br>
**44. url: '/aid/pull/mypost'<br>**
    methods: Not specify<br>
    content: get all the new posts that a specific author can view from the server<br>
    return: return 404 if not log in; return None and 200 if author id is none; return post and 200 if success<br><br>
**45. url: '/authorName/mypost'<br>**
    methods: Not specify<br>
    content: get all posts by author name<br>
    return: render mypost.html if logged in, otherwise return 404<br><br>
**46. url: '/authorName/mypost/delete/pid'<br>**
    methods: Not specify<br>
    content: delete my post by author<br>
    return: get result and render mypost.html,otherwise return 404<br><br>
**47. url: '/friendrequest'<br>**
    methods: GET,POST<br>
    content: Public API: receieve the friend request from a remote server<br>
    return: return a response of status<br><br>
**48. url: '/service/posts'<br>**
    methods: GET<br>
    content: Public API: all posts marked as public on the server<br>
    return: retuan all posts that are public on all the connecting server<br><br>
**49. url: '/global/authors'<br>**
    methods: GET<br>
    content: Public API: send glabal authors to remote servers<br>
    return: return a json of payload<br><br>
**50. url: '/permission/image/imagename'<br>**
    methods: GET<br>
    content: view images that have permission<br>
    return: send the image that have a permission<br><br>
**51. url: '/authorName/postpermission/pid'<br>**
    methods: PUT,POST<br>
    content: upload post's permission by author <br>
    return: reutrn 404 if not log in, otherwise return a json of status<br><br>