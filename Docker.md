# So, what's a Docker?

To keep it simple, it's a program (kind of a software suite, even) that allows you to package everything a project needs to run into one handy bundle called a container, which is then easily shared with colleagues and customers, allowing them to run your software with minimal kerfuffle.

Docker was born as a solution to the "it works on my device" problem, where a developer with a bunch of dependencies already set up from previous projects is able to get their software to run with minimal additional setup. When other users get their hands on the software, it's unlikely they have the exact same software as the original developer, causing it to have compilation failures, runtime errors, or other issues due to missing dependencies.

Docker allows the developer to bypass "works on my device" by basically shipping out the whole device, with all necessary dependencies and quirks, without it requiring a catastrophic amount of bandwidth or storage space.

You don't see it, but Docker is likely to be all around you - it's strongly supported by multiple companies, such as Microsoft and IBM, and lists ING, Spotify, Pinterest, and the New York Times as companies that use Docker.

Sounds exciting, huh? If you want in on the fun, good news! I'm gonna tell you how!

# So, how do I get Docker?

To get Docker, visit the official website at [https://www.docker.com/](https://www.docker.com/). Near the top, you should already have the option to download Docker Desktop - that's the client you'll be using!

![image](https://github.com/user-attachments/assets/63382024-66b9-42d3-9215-57120c112c5e)

Hover over the download button and choose the version corresponding to your operating system. I'm using Windows AMD64, so we'll have to go with that.
It's okay if you don't guess correctly what version you're using. Your OS should just tell you it won't be able to run, and you can just try a different version.

If you're running a different OS, the process might look a little different, but here's how it goes for me.

Once the installer is downloaded and you open it, you should get a screen like this on Windows.

![image](https://github.com/user-attachments/assets/0ea26fe6-fe28-4d18-8d7e-8b3691aba212)

The defaults will do fine for this step. Windows Containers potentially cause security problems in your device, so it's best to leave them off if you're a normal user. Click OK to proceed.

![image](https://github.com/user-attachments/assets/ad7e9188-f55e-43f2-ac68-726e8d090e66)

Docker will start installing the things it needs to get to work. Give it some time to do so. In the meantime, get a cup of coffee, tea, or your preferred hot beverage, or spend the time writing documentation about it on your second screen if you're me. :^)

![image](https://github.com/user-attachments/assets/711601e9-2fd3-444b-9e2a-17e3ac953c6f)

Eventually it'll finish installing. Go ahead and press Close.

Now you can open Docker Desktop. Agree to the subscription term (if you aren't working for a big corporation it's totally irrelevant to you) and wait a moment.

![image](https://github.com/user-attachments/assets/0832b50a-1c21-4a99-9c6c-3beffa1ebc17)

Log in or sign up as a personal user (assuming you are one).

![image](https://github.com/user-attachments/assets/0a3dc278-7f6d-4072-8a1e-f94fd417af7d)

Do this survey, or skip it, depending on how you're feeling.

![image](https://github.com/user-attachments/assets/fbdc3be3-f513-4a28-9dad-a2c18e195c1c)

Welcome to Docker! We'll go over what else you can do here in the next chapter.