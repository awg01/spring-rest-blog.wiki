## To do
- [x] rest api for posts
- [ ] pagination and sorting
- [ ] rest api for comments
- [ ] refactor service implementation class
- [ ] securing mysql password in application.properties using java encryption
- [ ] securing rest api
- [ ] login and signup rest api
- [ ] swagger documentation
- [ ] writing test cases -in progress
- [x] deployment on aws

## API Endpoints 
1. Create a post
   - method : POST
   - url : http://localhost:8000/api/posts/
   - request json : `{
    "title": "spring rest api fourth post",
    "description": "my fourth post",
    "content": "testing rest api endpoint" 
}`
1. Get all posts
   - method : GET
   - url : http://localhost:8000/api/posts/
   - response json : `[{"id":1,"title":"spring rest api","description":"my first post","content":"testing rest api endpoint"},{"id":2,"title":"spring rest api second post","description":"my second post","content":"testing rest api endpoint"},{"id":3,"title":"spring rest api thirs post","description":"my third post","content":"testing rest api endpoint"},{"id":4,"title":"spring rest api fourth post","description":"my fourth post","content":"testing rest api endpoint"}]`

## AWS web services used 
- AwS EC2
- AWS RDS
- AWS Elastic Beanstalk
- AWS cloud object storage