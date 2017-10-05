### fcgi Function has built in allocation memory management, it will be auto **free** for every session request.

Sample: 

```c
int getProfile(FCGX_Request *request, ffunc_session_t * session) {
        int* newId = (char*)ffunc_alloc(session, sizeof(int));
	flog_info("%s\n", "you reach here with get Request");

	if (session->query_str) {
	    char *userID = (char*) ffunc_getParam("userId", session->query_str);
	    if (userID) {
                *newId = atoi(userID);
		write_out("This user %s has new id= %d\n", userID, *newId); // the param @userId
            }
	}

	return 1; // return 1 to make finished request.
}
```