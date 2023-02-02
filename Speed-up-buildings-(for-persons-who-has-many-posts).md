This section explains to speed up buildings for persons who has many posts.

# Additional requirements

- [Nx Cloud](https://nx.app/)

# Steps

1. Run the following command to generate an access token of Nx Cloud

```bash
yarn install && yarn nx g @nrwl/nx-cloud:init
```

2. Note the value of `accessToken` in `nx.json` in the project root
3. Run the following command to delete `accessToken` from `nx.json`

```sh
git checkout -- nx.json
```

4. Open [Nx Cloud](https://nx.app/) in a browser and sign up and sign in
5. Select "Connect a Workspace"

<img src="https://user-images.githubusercontent.com/1063435/215296989-296836ae-42f1-42d4-b238-696cbd261722.png" width="600">

6. Select "Yes, I'm using @nrwl/nx-cloud" at "01 Check for Nx Cloud package"

<img src="https://user-images.githubusercontent.com/1063435/215296991-313ebd38-252a-40d7-9ef2-80ff33347a96.png" width="480">

7. Select "Connect The Workspace" at "03 Setup The Access Token" and input the value of `accessToken` which you noted before

<img src="https://user-images.githubusercontent.com/1063435/215296993-3e407498-9202-435e-bd9c-e385ae4a5152.png" width="480">

8. Select "View Your Workspace" and go back to the terminal
9. Confirm `NOTION_API_SECRET` is set to an environment variable properly

```sh
echo $NOTION_API_SECRET
```

If not so, set your Notion API secret.

```sh
export NOTION_API_SECRET=<YOUR_NOTION_API_SECRET>
```

10. Confirm `DATABASE_ID` environment variable is equivalent with the Cloudflare Pages building environment

```sh
echo $DATABASE_ID
```

Set the same value if it's not same.

```sh
export DATABASE_ID=<YOUR_DATABASE_ID>
```

11. Set the value of `accessToken` which you noted before to an environment variable as `NX_CLOUD_ACCESS_TOKEN`, and confirm it

```sh
export NX_CLOUD_ACCESS_TOKEN=<The value of accessToken>
echo $NX_CLOUD_ACCESS_TOKEN
```

12. Run the following command to generate the caches

```sh
yarn cache:fetch
```

13. Run the command again to confirm whether the caches are generated (if the caches are generated properly, the command will be done faster than previous)
  * The caches will be updated automatically if `last_edited_time` of Notion Page are changed so you don't need to run the command after this confirmation

```sh
yarn cache:fetch
```

14. Open Nx Cloud in a browser and confirm whether the result is "Local Cache Hit"

<img src="https://user-images.githubusercontent.com/1063435/215297425-be6ce7cd-15be-46db-b7b0-278acde15970.png" width="480">

<img src="https://user-images.githubusercontent.com/1063435/215297426-c6292008-3268-4eac-8073-9484fbf0cae0.png" width="480">

15. Open [Cloudflare Pages](https://pages.cloudflare.com/) and go to "Environment variables", set the value of `accessToken` as `NX_CLOUD_ACCESS_TOKEN` into both Production and Preview

<img src="https://user-images.githubusercontent.com/1063435/216225421-a880846d-3683-478d-ad29-9e678a525d41.png" width="480">

16. Go to the build settings

<img src="https://user-images.githubusercontent.com/1063435/215303878-d674cf07-86cf-4df7-8ea7-ecd3c693de7d.png" width="480">

17. Change "Build command" as the following and save

```bash
npm run build:cached
```

<img src="https://user-images.githubusercontent.com/1063435/215303883-819ba65b-1dfd-4213-b4be-0e796af8d352.png" width="480">

18. Push the branch to GitHub to deploy, and go to Nx Cloud to confirm whether the result is "Remote Cache Hit"

<img src="https://user-images.githubusercontent.com/1063435/215297683-450ef3e5-2938-4a37-9e4b-e9ae04d75a11.png" width="480">