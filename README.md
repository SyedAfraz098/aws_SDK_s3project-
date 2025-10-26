# aws_SDK_s3project-
Spring Boot project integrating AWS S3 for secure file upload, download, listing, and deletion using the AWS SDK. Features clean REST APIs, environment-based configs, and IAM-authenticated private bucket access.


Client (Frontend / Postman)
   ↓
S3Controller  (@RestController)
   ↓
S3Service     (@Service)
   ↓
S3Client      (AWS SDK Bean)
   ↓
Amazon S3 Bucket

Exposes REST endpoints (/upload and /download/{filename}) to the client.
Uses S3Service to perform business logic (upload/download).

⚙️ Key Annotations:

@RestController: Combines @Controller + @ResponseBody.
Makes the class capable of handling HTTP requests and automatically serializing responses (like strings, JSON, byte arrays).

@Autowired: Dependency Injection (DI) provided by Spring.
Automatically injects the S3Service instance managed by Spring’s container.

@PostMapping & @GetMapping:
Define the HTTP endpoints and methods (POST for upload, GET for download).

@Service:
Marks this class as a Service layer bean — a part of business logic.
It’s a specialization of @Component.
Spring will automatically detect it and manage it as a bean.
Handles the core business logic — talking to AWS S3 using S3Client.

@Value:
Injects property values from application.properties file (e.g., bucket name).

Annotation	Purpose	Why Used
@RestController	Handles web requests and responses	To make this a REST API controller
@Service	Marks business logic class	To represent the service layer
@Autowired	Injects dependencies automatically	To use beans without manually creating them
@Value	Injects configuration values	To use bucket name/keys from properties file
@PostMapping, @GetMapping	Map HTTP methods to endpoints	To define REST routes

🧠 Why You Don’t Need Public Access
When you use the AWS SDK (like S3Client in your Spring Boot app), you’re authenticating using your AWS credentials:
AwsBasicCredentials.create(accessKey, secretKey)

That means:
The SDK signs every request with AWS Signature Version 4.
AWS knows who you are (your IAM user or role).
You can access any private bucket/object that your credentials have permission for.
So even if the bucket is private, your backend can still upload, download, list, and delete files — as long as your IAM user or role has the correct permissions.

3️⃣ How SDK Access Works (Behind the Scenes)
When your Spring Boot app runs:
It uses the S3Client configured with credentials.
The SDK signs every HTTP request using those credentials.
AWS verifies the signature.
If your IAM user/role has the correct permission, AWS S3 allows the operation.

➡️ No need for the bucket or objects to be public.
➡️ No one else can access the data without credentials.
