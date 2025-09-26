### What is JSON Web Token?
JSON Web Token (JWT) is a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. 
JWTs can be signed using a secret algorithm with the HS256 (HMAC) or RSA algorithm.
=> in Short : 
JWT (JSON Web Token) is a compact, URL-safe token used for authentication and authorization.


HMAC (HS-256)- client and server have the Same secrete key 
RSA: The client has a public and the server has a private key pair using RSA.

https://jwt.io/introduction

### How JWT works in ASP.NET Core

* User login with valid credentials.
* Server generates JWT using secret key, includes claims + expiry.
* Client stores token (usually in localStorage/cookie).
* For every request, client sends JWT in Authorization header → Bearer <token>.
* Middleware validates token → signature, expiry, claims.
* If valid → request continues; if invalid → 401 Unauthorized.

It contains 3 parts:
--------------------
Header → algorithm & token type
Payload → user claims (Id, roles, expiry, etc.)
Signature → verifies integrity

* **Header**
---------
The header typically consists of two parts: the type of the token, which is JWT, and the signing algorithm being used, such as HS256 ( HMAC SHA256)  or RSA.

For example:

{
  "alg": "HS256",
  "typ": "JWT"
}
Then, this JSON is Base64Url encoded to form the first part of the JWT.

* **Payload**
------------
The second part of the token is the payload, which contains the claims. Claims are statements about an entity (typically, the user) and additional data. There are three types of claims: registered, public, and private claims.

* **Signature**
-------------
To create the signature part you have to take the encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that.
```
HMACSHA256(
   base64UrlEncode(header) + "." +
   base64UrlEncode(payload),
   secret
)
```
Here's an example of a JWT: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9. eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ. SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c

### How JWT validate request in .net core
------------------------------------------
In ASP.NET Core API, you can validate JWT tokens using middleware. Here's a general outline of how to validate a request using a JWT token:
1. Install Required Packages:
Install-Package Microsoft.AspNetCore.Authentication.JwtBearer
2. Configure JWT Authentication:
In the Startup.cs file, configure JWT authentication in the ConfigureServices. **This configuration is validate JWT token **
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
        RoleClaimType = "role",   // 👈 tells ASP.NET Core which claim to treat as Role
        IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes("your-secret-key"))
    };
});
```

ValidateIssuer = true: This parameter specifies whether to validate the issuer (i.e., the entity that issued the token). Setting it to true ensures that the token's issuer matches the one specified in the ValidIssuer parameter.

ValidateAudience = true: Similar to ValidateIssuer, this parameter specifies whether to validate the audience (i.e., the intended recipient of the token). Setting it to true ensures that the token's audience matches the one specified in the ValidAudience parameter.

ValidateLifetime = true: This parameter specifies whether to validate the token's expiration time. Setting it to true ensures that the token hasn't expired.

ValidateIssuerSigningKey = true: This parameter specifies whether to validate the signing key used to sign the token. Setting it to true ensures that the key used to sign the token matches the one specified in the IssuerSigningKey parameter.

**ValidIssuer:**= Configuration["Jwt:Issuer"]: This parameter specifies the valid issuer of the JWT token. It should match the issuer specified in the token.This is the issuer of the token, typically representing the identity provider. It should match the entity that issued the token. It could be the URL of your authentication server or a unique identifier.
Ex.
Azure AD: https://login.microsoftonline.com/{tenant-id}
IdentityServer: https://your-identity-server

**ValidAudience:** = Configuration["Jwt:Audience"]: This parameter specifies the valid audience for the JWT token. It should match the audience specified in the token.This is the audience for whom the token is intended. It represents the recipient of the token. In the context of an API, this would typically be the identifier of your API.
Ex. https://your-api.com

IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(Configuration["Jwt:SecretKey"])): This parameter specifies the key used to sign the JWT token. It creates a symmetric security key using the secret key specified in the configuration.


### How to Generate JWT Tokens in .net core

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
          new Claim(ClaimTypes.Role, role), // Add role here in role=["Admin","User"]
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

### 🔹 What is a Refresh Token?

Access Token → short-lived (10–15 mins).

Refresh Token → long-lived (days/weeks).

When access token expires → client sends refresh token to get a new access token without re-login.

Refresh token is stored securely (DB/Redis).

🔹 Refresh Token Flow

User logs in → server issues Access Token + Refresh Token.

Access token used for API calls.

When access token expires → client sends Refresh Token.

Server verifies refresh token in DB.

If valid → issue new Access Token (+ optionally new Refresh Token).

If invalid/expired → force login again.



### If I copy JWT token, will it work?

👉 Yes, it will work until it expires.
Because JWT is stateless – server does not check who is using it, only if it’s valid.
So if someone steals/copies your token, they can impersonate you.

* 🔒 How to restrict this (Token Protection)?

Short expiry + Refresh Token
Keep access tokens short (10–15 min).
Use refresh tokens to re-issue.

Store token securely
Never in plain cookies or localStorage.
Use secure cookies with HttpOnly + SameSite.

Token with IP / Device binding
Add Claim for IP/Device ID when generating token.
On each request → compare claim with current request.

If mismatch → reject.
Revoke/Blacklist Tokens
Keep refresh tokens in DB.

If stolen → revoke from DB so old token can’t be reused.
Use HTTPS always
Prevents token leakage over network.