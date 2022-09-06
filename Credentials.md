## About

This CLI is just a wrapper around [OpenSubtitles](https://opensubtitles.com/).

That means you have to have your own OpenSubtitles credentials if you want to download subtitles from their services.

To use their API, all you need is:

- `username`: you'll have to define one once you've created it;
- `password`: the same password you define in the account creation you'll be using here (tip: do not reuse passwords);
- `apiKey`: you'll have to create one once your account is created.

With this information, every time you use the CLI, it'll first do login to get an `Access Token` so you can find TvShows, series, movies, and also download subtitles.

> Check https://opensubtitles.stoplight.io/docs/opensubtitles-api/73acf79accc0a-login

To avoid asking you every single time your credentials, once you log in, your credentials information will be persisted in a JSON file inside your home directory (`~/.subtv/db.json`).

You can clean your credentials by selecting the option `Logout` in the main app.

## OpenSubtitles

### Creating an OpenSubtitles account

First, access https://opensubtitles.com/.

Then, click on the "register" icon:

![Screenshot 2022-09-05 at 08 30 59](https://user-images.githubusercontent.com/12464600/188377699-6473d095-1226-4bd4-a6c4-c56b7d901e6a.png)

A pop-up will appears. Fill in your information and then create on Register.

![Screenshot 2022-09-05 at 08 31 26](https://user-images.githubusercontent.com/12464600/188378447-7de53ac3-3bbb-4010-8bbd-f7b2c802d062.png)

Check your email for sign-up confirmation.

Once you confirm your account creation, go back to https://opensubtitles.com/ and do login.

### Creating your API Key

Now, you'll need an API key.

On your OpenSubtitle home page, click on your avatar, then `API Consumers`:

![Screenshot 2022-09-05 at 08 37 49](https://user-images.githubusercontent.com/12464600/188380915-cb19e5a3-250d-40c2-9567-76601cf0b1a6.png)

Click on the button `New Consumer` to create a new apiKey.

Give it any name of your preference (e.g., `SubTV Api key`), and click on `Save`:

![Screenshot 2022-09-05 at 08 41 24](https://user-images.githubusercontent.com/12464600/188381255-6210e1c8-665d-46e1-abbf-e6585b74d730.png)
