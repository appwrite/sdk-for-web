```javascript
import { Client, Account } from 'appwrite';

const client = new Client().setEndpoint(
    'https://<REGION>.cloud.appwrite.io/v1',
); // Your API Endpoint

const account = new Account(client);

const result = await account.listSSOProviders({
    email: 'email@example.com',
});

console.log(result);
```
