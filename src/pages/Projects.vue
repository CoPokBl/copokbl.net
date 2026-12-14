<script setup>
// Functions
import Project from "@/components/Projects/Project.vue";

function httpGetAsync(theUrl, verb, callback) {
  const xmlHttp = new XMLHttpRequest();
  xmlHttp.onreadystatechange = function() {
    if (xmlHttp.readyState !== 4) {
      return;
    }
    callback(xmlHttp.responseText, xmlHttp.status);
  }
  xmlHttp.open(verb, theUrl, true); // true for asynchronous
  xmlHttp.send(null);
}

function checkApi(elementId, url) {
  httpGetAsync(url, "GET", function callback(responseText, status) {
    let element = document.getElementById(elementId);

    if (status === 200) {
      // Ok
      element.innerHTML = "Online";
      return;
    }
    if (status === 0) {
      // Failed
      element.innerHTML = "Offline (Connection Failed)";
      return;
    }
    if (status === 500) {
      // Internal Server Error
      element.innerHTML = "Broken (Internal Server Error)";
      return;
    }
    // Unknown error
    element.innerHTML = "Error (" + status + ")";
  });

}


// Load HomeworkTrackerServer status
checkApi("homeworkServerStatus", "https://homeworktrack.serble.net:9897/api/");
checkApi("serbleApiStatus", "https://api.serble.net/swagger/index.html");
</script>

<template>
  <main>
    <div class="starter-template">
      <div class="p-4 d-flex flex-row">
        <div style="width:100%">
          <h1>My Projects</h1>
          <p class="lead">
            Here are some projects that I have created. Most are open source and can be found on my GitHub.
            Keep in mind that some of these projects are old and aren't maintained, as I can't maintain all of them at once.
          </p>
        </div>
      </div>
    </div>
    
    <hr>

    <div class="container">
      <div class="row projects-container">
        <project title="Serble" link_name="Website" link="https://serble.net" img_url="/projects/serble_logo.png">
          <p>
            Serble is my project where I make a tonne of services and online things. It is where I experiment with new things as
            well as make and host things that me and my friends use.
            The API is the account system and core of all the Serble projects. Plenty of my projects are considered Serble components
            and aren't listed here as there's too many, for those check out the <a href="https://serble.net">Serble Website</a>.
            The API is live at <a href="https://api.serble.net">api.serble.net</a> and is being used by <a href="https://serble.net">serble.net</a>
            among other things. It is currently <b id="serbleApiStatus">Loading Server Status...</b>.
            See <a href="https://status.serble.net">the status page</a> for a full server status summary.
          </p>
        </project>

        <project title="Cat Machine" link_name="Website" link="https://catvm.dev" img_url="https://catvm.dev/favicon.svg">
          <p>
            Cat Machine is a project I made with a friend of mine. It's a imaginary CPU instruction set with a virtual machine that runs it, 
            an assembly language and assembler, and higher level programming language written and designed from scratch called Catnip.
            The VM has a serial protocol that allows you to build in integrations in a way that allows applications in the VM to communicate with the host,
            this let's you create virtual hardware, it's how the rendering works, and there's even a VNIC that let's you link up other instances.
            Instances can be set to run at a specific clock speed, and the whole VM is deterministic. Want to try writing some CatASM? Try
            the <a href="https://catvm.dev/playground">website's playground</a>.
          </p>
        </project>

        <project title="Minecraft Dotnet" link_name="GitHub" link="https://github.com/CoPokBl/MinecraftDotnet" img_url="/projects/mc.webp">
          <p>
            Minecraft Dotnet is a set of Minecraft protocol libraries for .NET. It supports packet serialisation and deserialisation so is usable
            for both servers and clients. There's a library that lets you build up a server as a list of features so you can keep it without bloat.
            It targets the latest version of Minecraft.
          </p>
        </project>

        <project title="Ancraophobia" link_name="Website" link="https://ancraophobia.net" img_url="/projects/logo_with_background.png">
          <p>
            Ancraophobia is a game I made in Godot, it is a 3D investigation horror game where you investigate
            a haunted house to try and trap the ghost inside.
          </p>
        </project>

        <project title="Mouse Moves Food: The Game" link_name="Itch Page" link="https://calcilator.itch.io/mouse-moves-food-the-game" img_url="/projects/mousemovesfood.png">
          <p>
            This game is a game that me and 2 other friends made for a game jam over the course of 2 days.
            I'm quite proud of it but keep in mind that everything you see was produced in 48 hours,
            including every assets and sound.
          </p>
        </project>

        <project title="EsTools" link_name="Website" link="https://estools.net/overview.html" img_url="/projects/estools.png">
          <p>
            A general purpose Minecraft Spigot/CraftBukkit plugin inspired by EssentialsX but is designed to not override any default Minecraft commands
            and is more lightweight and simple. It supports every version from 1.0 to 1.21 which is every single downloadable Bukkit version. This is my
            project but had a lot of work done by <a href="https://github.com/Calcilore">a friend of mine</a>.
          </p>
        </project>

        <project title="Mangolise" link_name="GitHub" link="https://github.com/Mangolise" img_url="/projects/mangolise.png">
          <p>
            Mangolise is a development group consisting of me and 3 friends that develops Minestom libraries.
            We have made an anti cheat, a whole catalog of Minigames and some other things.
          </p>
        </project>

        <project title="Link Shortener" link_name="Website" link="https://srbl.cc" img_url="/projects/serble_logo.png">
          <p>
            This is a link shortener that I made as part of the Serble project.
            It is a very simple link shortener that allows you to shorten links and give them custom
            names if you'd like. It is hosted through CloudFlare workers for 100% uptime and edge deployment and uses
            CloudFlare's KV store for storage.
          </p>
        </project>

        <project title="Democracy Discord Bot" link_name="GitHub" link="https://github.com/CoPokBl/DemocracyBot" img_url="/projects/no_icon.png">
          <p>
            The democracy bot is designed to have one instance per guild. It allows users to vote on who should get guild permissions to
            do things like add/remove channels and add/remove roles.
          </p>
        </project>

        <project title="Ultimate UHC" link_name="GitHub" link="https://github.com/CoPokBl/UltimateUHC" img_url="/projects/no_icon.png">
          <p>
            Ultimate UHC is an Ultra Hardcore competition plugin for Minecraft Spigot/CraftBukkit, it was one of my first plugins, at one point I came back
            to it and completely refactored it (Literally all the code was in one class). This plugin allows you to host UHC games in 1.8-1.18.
          </p>
        </project>

        <project title="Better Combat" link_name="GitHub" link="https://github.com/CoPokBl/BetterCombat" img_url="/projects/no_icon.png">
          <p>
            Better Combat is a Minecraft Spigot/CraftBukkit plugin designed to improve 1.16 combat (although it works on most modern versions).
            This plugin is very old and is badly made but due to me losing interest in the latest version combat so I stopped updating it.
            It adds a very weird push mechanic as well as changing damage amounts, but I enjoyed it.
          </p>
        </project>

        <project title="Homework Tracker Server" link_name="GitHub" link="https://github.com/CoPokBl/HomeworkTrackerServer" img_url="/projects/no_icon.png">
          <p>
            This is an ASP.NET API project designed to allow users to save homework tasks on a server and access it on any device.
            This is just the server part of the project, I also made a client in Unity (I know it sounds really scuffed). This project
            was important because it was how I learned a lot about HTTP and ASP.NET, it was originally made using the TcpListener object
            in C#. This project is also when I learned a bit more about git and started using it better.
            I am hosting an instance of the server at
            <a href="https://homeworktrack.serble.net:9897/">homeworktrack.serble.net:9897</a> and it is currently <b id="homeworkServerStatus">Loading Server Status...</b>.
          </p>
        </project>

      </div>
    </div>
  </main>
</template>

<style>
.csharp {
  background-color: #9c19d2;
  outline-color: #7a1ac1;
  color: #340d5d;
}

.java {
  background-color: #e7a113;
  outline-color: #c7800d;
  color: #5d3b07;
}

.gdscript {
  background-color: #36aca4;
  outline-color: #319299;
  color: #12333b;
}

.cpp {
  background-color: #1d7fb1;
  outline-color: #1d61a5;
  color: #0d274d;
}

.python {
  background-color: #40aa59;
  outline-color: #348937;
  color: #26521f;
}

.shell {
  background-color: #b02a37;
  outline-color: #791e33;
  color: #4d1325;
}

.batch {
  background-color: #333030;
  outline-color: #212121;
  color: #797070;
}

.js {
  background-color: #d6c542;
  outline-color: #be9c41;
  color: #69570f;
}

.sql {
  background-color: #004fb6;
  outline-color: #02408c;
  color: #002260;
}
</style>
