Let’s start with creating an Auth0 project to start development. This project uses Auth0’s embedded login system. The documentation is not contains password-email embedded login. Here is the explanation how to create a development environment.

First, you need an Auth0 account. You can create directly [here](https://auth0.com/signup). After you signed in, the dashboard welcomes you. Let’s create an API on applications section. The image bellow shows the APIs screen.

![Screenshot%202024-01-05%20at%206 44 49%E2%80%AFAM](https://github.com/burasibizim/buildog/assets/33777045/dafb2924-4c6b-4ad1-8f64-1ddf051d182a=250x250)

You can directly press Create button and create your first API. There is a three input here; name, identifier and signing algorithm. First two is important. Fill the blanks and press the create. Signing Algorithm is fine to be RS256.

![Screenshot%202024-01-05%20at%206 46 03%E2%80%AFAM](https://github.com/burasibizim/buildog/assets/33777045/80ed68f9-c000-4325-9958-1e992e305afa)

After creating the API, the auth0 redirect you to the created API page. It might be show Quickstart section button doesn’t matter, just follow this documentation because auth0’s documentations are little bit messy. When we create a API, Auth0 directly create an application for that API. You can go to the applications and check it. Press the project created, It says (Test Application) next to it.

![Screenshot%202024-01-05%20at%206 50 38%E2%80%AFAM](https://github.com/burasibizim/buildog/assets/33777045/1f4466e0-7415-427c-b8fa-ee22042181dd)

Let’s go to the settings section and scroll to the bottom to reach **Advance Settings.** We need to change Grant Types to enable password login. Open the advance settings and select the Grant Type tab. You can see couple of **Grants** under this. The important one is password, Refresh Token right now. Select the password and refresh token. And make sure to save your changes.

![Screenshot%202024-01-05%20at%207 17 00%E2%80%AFAM](https://github.com/burasibizim/buildog/assets/33777045/f108d7a7-5409-4de3-b2ae-5853f04ecb62)

We enable the Refresh token and password. Turn back to the APIs page and select our API. Then, in settings we need to open Allow Offline Access to get refresh_token in response.

![Screenshot%202024-01-05%20at%207 18 47%E2%80%AFAM](https://github.com/burasibizim/buildog/assets/33777045/3d06a0fc-1802-4877-8ebf-a96240b8b7f8)

The second step is API Authorization Settings. We need to say which database we are using for this application. On the side bar, Settings page is there for Tenant Settings. (Settings > General > API Authorization Settings)

![Screenshot%202024-01-03%20at%208 10 25%E2%80%AFAM](https://github.com/burasibizim/buildog/assets/33777045/bd7aba43-957d-417a-9712-c0a6768b05dc)


In here we need to give our database name to **Default Directory** input. The default database name is **Username-Password-Authentication. *You can check the database name under Authentication > Database.*** Type your database name in default directory input and press save.

![Screenshot%202024-01-03%20at%208 12 07%E2%80%AFAM](https://github.com/burasibizim/buildog/assets/33777045/fd2a3a01-7757-433b-b2c8-8957ac14a19f)

Our Auth0 configuration is done right now! Let’s get our credentials and try to get some access_tokens 😎. Let's get our hands dirty. *If you haven't fork the project, you need to fork it and clone in your local.* 

Step three, you need to create an .env file to our backend application under **apps/api.** This .env file have to include given keys. These keys needed because we need to reach Auth0 with sending go client request.

```jsx
AUTH0_CLIENT_SECRET=
AUTH0_CLIENT_ID=
AUTH0_DOMAIN=
AUTH0_AUDIENCE=
```

Let’s turn back to the Auth0 for getting client secret, id, domain and audience. (Applications > {you project name} (Test Application) > Settings) You can directly copy your client secret, domain, id under Basic Information section.

![Screenshot%202024-01-05%20at%206 57 26%E2%80%AFAM](https://github.com/burasibizim/buildog/assets/33777045/a3f48115-2113-44c2-8a4d-621dcaf7be9a)

And you can reach the audience in APIs page. 

![Screenshot%202024-01-05%20at%206 59 03%E2%80%AFAM](https://github.com/burasibizim/buildog/assets/33777045/c5ef1003-15dd-45e6-97c0-81516932b330)

After creating API, go to the APIs settings and copy the identifier. Now, we can use the identifier as an audience parameter. 

If you do steps correctly, now you can see you code like this. *(Don’t try to use this keys because I already removed it)*

![Screenshot%202024-01-05%20at%207 00 02%E2%80%AFAM](https://github.com/burasibizim/buildog/assets/33777045/88fc44cc-9f3c-4746-a063-3276df29c58f)


Before some request to our api, we need to create user on Auth0 dashboard. Let’s go to the User Management > Users page and create a test user. I suggest you to use your own email address to get verification email. 

![Screenshot%202024-01-05%20at%207 08 09%E2%80%AFAM](https://github.com/burasibizim/buildog/assets/33777045/7b35a297-a294-4106-8579-007c6ef18703)


After create your email, you receive a confirmation email from Auth0. Confirm your email.

Right now, we are ready to get an access_token. Go to the terminal and run the application with `pnpm dev`. Our backend works on [http://localhost:3010/](http://localhost:3010/).

![Screenshot%202024-01-03%20at%208 43 18%E2%80%AFAM](https://github.com/burasibizim/buildog/assets/33777045/8232de3a-7e57-4387-8cb4-d2112d6cf1fa)


Let's experiment with Postman. The login endpoint for our backend is set at localhost:3010/auth/login. To proceed, you'll need to submit your email and password to this specific endpoint.


![Screenshot%202024-01-05%20at%207 19 32%E2%80%AFAM](https://github.com/burasibizim/buildog/assets/33777045/7a91a110-8853-4b16-b809-ccd3ea0f04ba)


