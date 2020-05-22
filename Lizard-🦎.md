There is a new, much simpler and much cleaner, way to define your cli commands and options. It is called __Lizard__ 🦎 and it is inspired by Laravel's Artisan commands. So you just need install the lizard tool and define all your your commands and options in the lizard.ts file in your project's root folder! Lizard actually is a wrapper around _Denomander_ api. 

## Instalation

To help you install __Lizard__ there is an installation script. Open your terminal, navigate to your project's root folder and run the following curl command.

```
curl -fsSL https://deno.land/x/denomander/lizard_installer.sh | sh
```

The script does only three things:
1. Creates a .lizard_installer.ts file which just executes your app
2. Creates a lizard.ts file which stores all your commands and options
3. Runs the deno install command which gives you the nice ```lizard``` clear run in terminal


## Usage

At first you have to __import__ the _Lizard_ tool for denomander's ```mod.ts``` file. This will give you an instance of _Lizard_ object which you have to __export__ after your commands declarations.

All the commands and options values passed by the user, will be stored in a _Denomander_ property with the name of your option and command so to access this you need a _Denomander_ instance. So just import __program__ (it is an instance of Denomander) alongside with __Lizard__ from ```mod.ts```

```javascript
import { Lizard, program } from "https://deno.land/x/denomander/mod.ts";

// Your commands goes here ...

export { Lizard };
```

To run your commands just type in your terminal:

```
lizard [command] {options}
```

### App Details (name, description, version)

There are two ways to define the app details. The first way is to define all details together and the second is to define them separately.

#### appDetails() 

Just call the appDetails() method passing an object with all details (app_name, app_description, app_version)

```javascript
import { Lizard, program } from "https://deno.land/x/denomander/mod.ts";

Lizard.appDetails({
  app_name: "Lizy",
  app_description: "A new Lizard App",
  app_version: "1.0.0"
});

export { Lizard };
```

#### appName(), appDescription(), appVersion()

If you want to define them separately call the method you want

```javascript
import { Lizard, program } from "https://deno.land/x/denomander/mod.ts";

Lizard
    .appName("Lizy")
    .appDescription("A new Lizard App")
    .appVersion("1.0.0")

export { Lizard };
```

### Command

Just call the command() method passing the name of the command and the callback function. If you want to also pass a description of the command, call the __describe()__ method and pass the description as _string_

```javascript
import { Lizard, program } from "https://deno.land/x/denomander/mod.ts";

Lizard.command("clone [url]", clone).describe("this is a description");

function clone(url: string) {
  console.log("clone from ..." + url);
}

export { Lizard };

```

### Options

Just like Artisan commands, Lizard are command-wise tool so every option should be declared in the command's block (after the command declaration)

```javascript
import { Lizard, program } from "https://deno.land/x/denomander/mod.ts";

Lizard.command("pull [url]", pull)
  .option("-f, --force", "pull with force")
  .describe("this is a description");

function pull(url: string) {
  console.log("pull from ..." + url);
}

export { Lizard };
```

In terminal:
```
lizard pull https://github.com/siokas/denomander --force
```

and of course you may pass a requiredOption()

```javascript
import { Lizard, program } from "https://deno.land/x/denomander/mod.ts";

Lizard.command("serve", server)
  .requiredOption("-p --port", "server port")
  .describe("this is a description");

function server() {
  console.log(program.port);
}

export { Lizard };
```

There's more to come...