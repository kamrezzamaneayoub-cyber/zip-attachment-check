# ZIP Attachment Check

This is a simple web application made using Java
and Spring Boot.

The user enters the file name and size in MB.
After clicking Check, the application shows
whether the file is safe to send or not.

## Technologies

- Java 21
- Spring Boot
- Thymeleaf
- HTML and CSS
- Maven

## Screenshots

### Safe file

File name: photos.zip  
Size: 10 MB

![Safe file](screenshots/safe.png)

### File too large

File name: documents.zip  
Size: 30 MB

![Large file](screenshots/too-large.png)

### Suspicious file

File name: photos.exe.zip  
Size: 5 MB

![Suspicious file](screenshots/suspicious.png)

## How to run

1. Open the project in IntelliJ IDEA.
2. Run ZipAttachmentCheckApplication.
3. Open http://localhost:8080 in your browser.