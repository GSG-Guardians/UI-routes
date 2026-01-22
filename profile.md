# My Profile Routes

GET   /profile  
- Fetch user profile data (name, email, phone, avatar)

PATCH /profile  
- Update user profile information

PATCH /profile/password  
- Change user account password

GET   /profile/payment-methods  
- Retrieve saved payment methods

PATCH /profile/payment-methods  
- Update user payment methods

GET   /profile/currencies  
- Get selected or available virtual currencies

PATCH /profile/currencies  
- Update preferred virtual currency

PATCH /profile/theme  
- Toggle or update user theme (dark / light)

POST  /auth/logout  
- Log out the current user
