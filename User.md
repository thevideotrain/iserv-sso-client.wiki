class `User`:
* [constructor](#constructor)(tokenSet, ssoClient)
* **TokenSet** tokenSet
* **[SSOClient](SSOClient)** ssoClient
* **TokenSetClaim** claims
* **String** accessToken
* **String** refreshToken
* **Date** accessTokenExpireDate
* **Array** roles
* **String** email
* **String** username
* **TokenSet** getTokenSet() - Returns the specified property
* **String** getAccessToken() - Returns the specified property
* **String** getRefreshToken() - Returns the specified property
* **Date** getAccessTokenExpireDate() - Returns the specified property
* **Array** getRoles() - Returns the specified property
* **String** getEmail() - Returns the specified property
* **String** getUsername() - Returns the specified property
* async [refreshAccessToken](#refreshaccesstoken)()

### refreshAccessToken
**await refreshAccessToken()**
Refreshes the user data and the access token using a refreshToken