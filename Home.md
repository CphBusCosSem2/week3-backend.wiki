##Code to loop list in jsp
Today I added an example of how to loop a list in jsp page. The list comes from the servlet attached to the session object.
The important files are the servlet: Front.java and the JSP page: showusers.jsp (and also the link to the show users which is placed in the feedback.jsp page.
```
<% users = (List<String>)session.getAttribute("users");
for(int i = 0 ; i < users.size(); i++){
   out.println(users.get(i)+"<br>");
}%>
```