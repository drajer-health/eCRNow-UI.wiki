### **Overview**
This document outlines the process for implementing a refresh token mechanism to ensure seamless user authentication without requiring re-login due to access token expiration.

### **Process Steps**

1. **Get Token Expiry Time**  
   - Extract the expiration time from the access token (JWT payload).  
   - Convert the expiry time into minutes.  

2. **Calculate Refresh Time**  
   - Set the refresh trigger time as `expiry time - 1 minute` (configurable).  
   - Example: If the access token expires in 5 minutes, refresh it at 4 minutes.  

3. **Schedule Token Refresh**  
   - Set a timer to call the refresh token endpoint at the calculated time.  
   - Ensures the user does not get logged out unexpectedly.  

4. **Request New Tokens**  
   - When the refresh time is reached, send a request to the refresh token endpoint.  
   - Use the refresh token to get a new access token and refresh token.  

5. **Update Tokens**  
   - Store the newly received access and refresh tokens.  
   - Reset the timer based on the new token’s expiry.  

6. **Handle Expiry Issues**  
   - If the refresh request fails (e.g., refresh token expired), log out the user.  
   - Redirect to the login page and request reauthentication.  

### **Flowchart**
```mermaid
sequenceDiagram
    participant User
    participant App
    participant Keycloak

    User->>App: Logs in
    App->>Keycloak: Sends login credentials
    Keycloak->>App: Returns Access & Refresh Token
    App->>App: Extracts expiry time from token
    App->>App: Calculates refreshTokenRefreshTime (Expiry - 1 min)

    loop Every refreshTokenRefreshTime
        App->>Keycloak: Requests new tokens with Refresh Token
        Keycloak->>App: Returns new Access & Refresh Token
        App->>App: Updates stored tokens
    end

    Note over App: If refresh fails, log out the user.
```

### **Conclusion**
This mechanism ensures uninterrupted authentication by dynamically refreshing tokens before they expire, avoiding unnecessary logouts while maintaining security.

