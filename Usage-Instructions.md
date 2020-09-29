## Cloning the Template

Create a new repository using this template using Github's **`Use This Template`** button.

## Developing the Project

Pre-requisites: [`Git`](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git "Download Git"), [`Python 3.8`](https://www.python.org/downloads/ "Download Python"), [`NodeJS v12`](https://nodejs.org/en/download/ "Download NodeJS")

1. Clone the newly created repository to your machine

   ```shell
   ❯ git clone https://github.com/[username]/[reponame].git
   ❯ cd [reponame]
   ```

2. Initialize the project

   ```shell
   ❯ make init
   ```

3. Open 2 terminal windows

   - In the first terminal, start the flask development server

      ```shell
      ❯ make dev-flask
      ```

   - In the second terminal, start the react development server

      ```shell
      ❯ make dev-react
      ```

**Note:** On windows, use `make.bat` instead of `make`.

You can run a combined production build using `make prod`

## Deploying to Heroku

Pre-requisites: [`Heroku CLI`](https://devcenter.heroku.com/articles/heroku-cli "Heroku CLI")

1. Create a new Heroku app with Heroku Buildpack Subdir

   ```shell
   ❯ heroku create [app-name] --buildpack https://github.com/negativetwelve/heroku-buildpack-subdir
   ```

2. Add the following secrets in the project Github repository ([Create repository secrets](https://docs.github.com/en/free-pro-team@latest/actions/reference/encrypted-secrets#creating-encrypted-secrets-for-a-repository))

   - **HEROKU_API_KEY**: Heroku API key from [Account Page](https://dashboard.heroku.com/account)
   - **HEROKU_APP_NAME**: Name of Heroku app
   - **HEROKU_EMAIL**: Email registered with Heroku

3. To deploy, [create a new release on Github](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/managing-releases-in-a-repository#creating-a-release), and check for progress in Github Actions tab