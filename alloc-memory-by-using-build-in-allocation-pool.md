### fcgi function engine has built in allocation memory management, it will be auto ## free for every session request.

Sample: 

```c
int getProfile(FCGX_Request *request, csif_t * csif) {
        int* newId = (int*)csif_alloc(csif, sizeof(int));
	flog_info("%s\n", "you reach here with get Request");

	csif_t *session = csif_get_t();  // You can get back the session anytime by calling csif_get_t();

	if (session->query_str) {
	    char *userID = (char*) csif_getParam("userId", session->query_str);
	    if (userID)
		write_out("output= %s\n", userID); // the param @userId
	}

	return 1; // return 1 to make finished request.
}
```c