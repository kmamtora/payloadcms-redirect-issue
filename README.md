### Clone to reproduce the issue of internal redirect

After you click the `Deploy` button above, you'll want to have standalone copy of this repo on your machine. If you've already cloned this repo, skip to [Development](#development).

### Development First [clone the repo](#clone) if you have not done so already

1. `cd my-project && cp .env.example .env` to copy the example environment variables. You'll need to add the DATABASE_URL from your Cloud project to your `.env` if you want to use S3 storage and the MongoDB database that was created for you.
2. ```
   docker compoe up -d
   ```

   run the posrgress locally
3. `pnpm install && pnpm dev` to install dependencies and start the dev server
4. Open Chrome broswer and inspect and open network tab
5. open `http://localhost:3000` to open the app in your browser
6. you will notice **307 internal redirect**
7. If not then open incognito mode open network tab and hit the url `http://localhost:3000` now observer **307 internal redirect** it will be the first request
