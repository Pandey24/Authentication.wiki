### What is JSON Web Token?
JSON Web Token (JWT) is a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. 
JWTs can be signed using a secret algorithm with the HS256 (HMAC) or RSA algorithm.

HMAC (HS-256)- client and server have the Same secrete key 
RSA: The client has a public and the server has a private key pair using RSA.

https://jwt.io/introduction

### How does JWT Authorization work?

Authorization: This is the most common scenario for using JWT. Once the user is logged in, each subsequent request will include the JWT, allowing the user to access routes, services, and resources that are permitted with that token. Single Sign On is a feature that widely uses JWT nowadays, because of its small overhead and its ability to be easily used across different domains.
 * The process typically begins with a user providing credentials (e.g., username and password) to a server for authentication.
 * The server sends the JWT back to the client.
 *The client includes the JWT in the Authorization header of subsequent HTTP requests when accessing protected resources.
 * The server, upon receiving the JWT, verifies its signature using the previously shared secret or public key.
 * If the signature is valid, the server decodes the Header and Payload.
 * The server uses the claims to authorize the client's access to specific resources.
 * JWTs can have an expiration time (claim exp), limiting their validity.

### What is the JSON Web Token structure?
In its compact form, JSON Web Tokens consist of three parts separated by dots (.), which are:
Header
Payload
Signature

**Header**
The header typically consists of two parts: the type of the token, which is JWT, and the signing algorithm being used, such as HS256 ( HMAC SHA256)  or RSA.

For example:

{
  "alg": "HS256",
  "typ": "JWT"
}
Then, this JSON is Base64Url encoded to form the first part of the JWT.

**Payload**
The second part of the token is the payload, which contains the claims. Claims are statements about an entity (typically, the user) and additional data. There are three types of claims: registered, public, and private claims.

**Signature**
To create the signature part you have to take the encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that.
```
HMACSHA256(
   base64UrlEncode(header) + "." +
   base64UrlEncode(payload),
   secret
)
```
Here's an example of a JWT: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9. eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ. SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c

### How to use JWT in .net core
1. Install Required Packages:
Install-Package Microsoft.AspNetCore.Authentication.JwtBearer
2. Configure JWT Authentication:
In the Startup.cs file, configure JWT authentication in the ConfigureServices 
```c#
 services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
.AddJwtBearer(options =>
{
    options.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuer = true,
        ValidateAudience = true,
        ValidateLifetime = true,
        ValidateIssuerSigningKey = true,
        ValidIssuer = "your-issuer",
        ValidAudience = "your-audience",
        IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes("your-secret-key"))
    };
});
```
**ValidIssuer:** This is the issuer of the token, typically representing the identity provider. It should match the entity that issued the token. It could be the URL of your authentication server or a unique identifier.
Ex.
Azure AD: https://login.microsoftonline.com/{tenant-id}
IdentityServer: https://your-identity-server

**ValidAudience: **This is the audience for whom the token is intended. It represents the recipient of the token. In the context of an API, this would typically be the identifier of your API.
Ex. https://your-api.com

3.Generate JWT Tokens:
Create a method to generate JWT tokens. This can be done using a library like System.IdentityModel.Tokens.Jwt:

```csharp
Copy code
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using Microsoft.IdentityModel.Tokens;

public string GenerateJwtToken()
{
    var claims = new[]
    {
        new Claim(ClaimTypes.Name, "your-username"), // Replace with user-specific claims
        new Claim(ClaimTypes.Role, "your-role")
        // Add more claims as needed
    };

    var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes("your-secret-key")); // Replace with your secret key
    var credentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

    var token = new JwtSecurityToken(
        "your-issuer", // Replace with your issuer
        "your-audience", // Replace with your audience
        claims,
        expires: DateTime.Now.AddMinutes(30), // Set expiration time
        signingCredentials: credentials
    );


    return new JwtSecurityTokenHandler().WriteToken(token);
}

```
4.Use JWT Authentication in Controllers:
Apply [Authorize] attribute to controllers or actions that require authentication:

csharp
Copy code
[Authorize]
public class SecureController : ControllerBase
{
    // Your secure actions
}