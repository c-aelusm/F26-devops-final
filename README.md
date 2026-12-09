## Building, Running, and Testing

To build the docker container, open a terminal and input "docker build -t url-shortener ."

To run it, input "docker run -d --name url-shortener -p 3000:3000 url-shortener"
(If port 3000 is already in use, you can change the it here, in the Dockerfile, and in server.js)

To configure the inventory, open the "inventory.ini" file and change the indentifier inside the
brackets to whatever operating system you're using, and change the IP address to the internal
IP address of the target virtual machine

To run the ansible playbook, on a machine with ansible set up, open a terminal and input
"ansible-playbook --private-key ~/path/to/private/key -i inventory.ini deploy.yml"
and replace the key file path with the path to your actual private ssh key

To test the playbook ran correctly, make sure you are on your target machine and run the following
tests (assuming you are using port 3000):

### Test 1: Verify the Application Is Running
```bash
curl -i http://localhost:3000/
```
Expected result:
- An HTTP `200 OK` response.
- HTML containing the application's frontend.
### Test 2: Create a Shortened URL
```bash
curl -i -X POST http://localhost:3000/api/shorten \
-H 'Content-Type: application/json' \
-d '{"url":"https://example.com"}'
```
Example response body:
```json
{
"originalUrl": "https://example.com/",
"shortUrl": "http://localhost:3000/a3f291",
"existing": false
}
```
Expected result: HTTP `201 Created` when submitting a URL that has not been
shortened previously. Your generated identifier and base URL may differ from the
example.
### Test 3: Verify Duplicate Prevention
Execute the same request again:
```bash
curl -i -X POST http://localhost:3000/api/shorten \
-H 'Content-Type: application/json' \
-d '{"url":"https://example.com"}'
```
Expected result:
- HTTP `200 OK`.
- The same shortened URL returned by the previous request.
- The `existing` property is `true`.
### Test 4: Verify Redirection
Using the identifier generated in Test 2, execute the following command. Replace
`a3f291` with your actual identifier.
```bash
curl -i http://localhost:3000/a3f291
```
Expected response headers:
```http
HTTP/1.1 302 Found
Location: https://example.com/
```
The `Location` header identifies the website to which the application redirects
users. You do not need to follow the redirect to verify it.
### Test 5: Verify Invalid Input Handling
```bash
curl -i -X POST http://localhost:3000/api/shorten \
-H 'Content-Type: application/json' \
-d '{"url":"not-a-url"}'
```
Expected result: HTTP `400 Bad Request` and a JSON error message.

## AI
Claude was used in this project. I used it to debug my ansible playbook by feeding it the errors I was
getting and having it explain what was going wrong. I verified its accuracy by rerunning my program
and making sure there were no errors.

## Other Sources
For configuring Dockerfile:      
https://builder.aws.com/content/2mZS8pQknB6xAsjPK3cYH63mFps/dockerfile-for-a-nodejs-application

For help with playbook:     
https://www.digitalocean.com/community/tutorials/how-to-use-ansible-to-install-and-set-up-docker-on-ubuntu-22-04#step-6-reviewing-your-complete-playbook

https://oneuptime.com/blog/post/2026-02-21-ansible-deploy-nodejs-application/view

https://www.geeksforgeeks.org/devops/how-to-install-git-using-ansible/

https://www.google.com