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

# So, what do I do now that I have Docker?

### I will give you a disclaimer: the Docker learning center you'll find in the Docker Desktop app is a way better source of information than me, but I'll still tell you a bit about what you can do because I'm ~~legally obliged to~~ here to support you.

Check in the bottom right. If you see "Update", you should do that first and foremost, just to be up-to-date. After that, look a little to the left from there.

Open the Terminal.

![image](https://github.com/user-attachments/assets/b555d0a6-0761-4570-9bbd-22839dc4ec83)

This is where you can run your Docker commands in a quick and compact fashion. Plus, it makes you feel cooler compared to using the UI!

![image](https://github.com/user-attachments/assets/2629170c-92b6-49af-b984-70b340ebefa6)

Go ahead and enable it. Should look like this.



# So, what's a Dockerfile?

That's not referring to a person who really, really likes Docker! (That would be pronounced differently.)

The Dockerfile is a file containing instructions to run for when you decide to compile your code into a Docker image (images are used to run containers). Have you ever worked with a .bat file? It's similar to that - you're passing on instructions that will be used in the Terminal (though for Dockerfiles it'll run in the Docker terminal, not your usual shell, so the instructions require a slightly different language and syntax).

Here's a look at a Dockerfile, this one having been provided by Docker in the "How do I run a container?" learning center tutorial:

`\# Start your image with a node base image
FROM node:18-alpine

\# The /app directory should act as the main application directory
WORKDIR /app

\# Copy the app package and package-lock.json file
COPY package*.json ./

\# Copy local directories to the current local directory of our docker image (/app)
COPY ./src ./src
COPY ./public ./public

\# Install node packages, install serve, build the app, and remove dependencies at the end
RUN npm install \
    && npm install -g serve \
    && npm run build \
    && rm -fr node_modules

EXPOSE 3000

\# Start the app using serve command
CMD [ "serve", "-s", "build" ]`

That's a handful, isn't it? Let's break it down a little further - the comments provided by the original author (thanks, Cody Rigney!) are already quite helpful, but we can look deeper.

`FROM node:18-alpine`
This container will be based off a version of node.js, a Javascript-based platform for server-side and networking applications. This sets up the backend for us.

`WORKDIR /app`
The equivalent of "mkdir app" and "cd app" in succession, this states we wish to run everything into the directory "app" inside of the folder we're running this file from. "app" will hold most of the code we're running.

`COPY package*.json ./`
We're copying all the files containing "package" in their name and the .json format into "app" from the node base image we declared earlier. This will include a list of dependencies we'll need later.

`COPY ./src ./src
COPY ./public ./public`
This copies over more code we'll need to run the program from the node base image.

`RUN npm install \
    && npm install -g serve \
    && npm run build \
    && rm -fr node_modules`
This calls Node Package Manager to:
1. install all necessary dependencies for the app
2. install "serve", which will be necessary to run the app and make it properly visible on our localhost
3. build the app, converting all the code we've just written into beautiful binary that our computer knows how to interpret
4. remove the entire node-modules directory by force, since it tends to be an extremely large folder with all the dependencies we just needed

`EXPOSE 3000`
Expose gate 3000, allowing us to actually access our folder by typing "localhost:3000" into a browser of our choice.

`CMD [ "serve", "-s", "build" ]`
We've finally done all the pre-amble! Finally, we tell the terminal to serve the app with the -s flag and build the app one last time. With this, we've finally got the app up and running!

A lot of work sure goes into running a silly little test app, huh?