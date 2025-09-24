## Types of authentication
1. Cookie Authentication

Stores the user’s identity in an encrypted cookie after login.

Common in traditional web apps (MVC/Razor Pages).

The cookie acts as a session token.

Example: ASP.NET Identity uses this.
```

builder.Services.AddAuthentication("MyCookieAuth")
    .AddCookie("MyCookieAuth", options =>
    {
        options.LoginPath = "/Account/Login";   // redirect if not logged in
        options.AccessDeniedPath = "/Account/Denied";
    });
```

3. OAuth2 / OpenID Connect

Industry standard for delegated authentication & authorization.

Works with external identity providers like:

Azure AD / Microsoft Identity

Google / Facebook / GitHub

OIDC is built on top of OAuth2, adds user identity info.

Used when integrating SSO (Single Sign-On).

2. JWT (Bearer Token) Authentication

Uses a JSON Web Token in the Authorization: Bearer <token> header.

Stateless (no session stored on server).

Common in Web APIs, Microservices, Mobile apps, SPA (Angular/React).

Often combined with OAuth2/OpenID Connect.

. API Key Authentication

Client includes an API key in a header or query string.

Simple but less secure than JWT/OAuth.

Often used for service-to-service or public APIs.

### What is Multi-factor (multi-cast) Authentication?

I think you mean Multi-Factor Authentication (MFA) (sometimes people call it multi-step or multi-layer authentication).

It means more than one authentication factor is required.

Example:

First factor → Something you know (Password, JWT, API Key).

Second factor → Something you have (OTP via SMS/Email/App, Authenticator code).

Optional third → Something you are (Biometric, fingerprint, face).

2. Flow for OTP-based authentication after first login

Step 1: User login (username/password or any auth)

Validate credentials.

If valid → mark user as "partially authenticated".

Redirect to OTP verification page.

Step 2: Generate OTP

Generate 6-digit random code.

Store in DB / cache (with expiry, e.g. 5 minutes).

Send via Email/SMS.

Step 3: Verify OTP

User enters OTP.

Validate OTP against DB/cache.

If valid → issue full authentication cookie (or JWT).

If invalid → reject and ask again.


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

### How JWT validate request in .net core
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