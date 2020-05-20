There is a new, much simpler and much cleaner, way to define you cli commands and options. It is called __Lizard__ 🦎 and it is inspired by Laravel's Artisan commands. So you just install the lizard tool and create a lizard.ts file in your project's root folder with all your commands and options! Actually it is a wrapper around _Denomander_ api. 

## Instalation

To install __Lizard__ 🦎just call the deno install command in your terminal:

```
deno install --allow-run --allow-read --allow-net -n lizard https://deno.land/x/denomander/lizard_installer.ts
```

Now you have to create a file called ```lizard.ts``` and place it in your project's root folder.

## Usage

> There is an example file in the __Denomander__ project's root called ```lizard.ts```

At first you have to __import__ the _Lizard_ tool for denomander's ```mod.ts``` file. This will give you an instance of _Lizard_ object which you have to __export__ after your commands declarations.

All the commands and options values passed by the user, will be stored in a _Denomander_ property with the name of your option and command so to access this you need a _Denomander_ instance. So just import __program__ (it is an instance of Denomander) alongside with __Lizard__ from ```mod.ts```

```javascript
import { Lizard, program } from "./mod.ts";

// Your commands

export { Lizard };
```

To run your commands just enter:
```
lizard [command] {options}
```

### App Details (name, description, version)

There are two ways to define the app details. The first way is to define all details together and the second is to define them separately.

#### appDetails() 

Just call the appDetails() method passing an object with all details (app_name, app_description, app_version)

```javascript
import { Lizard, program } from "./mod.ts";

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
import { Lizard, program } from "./mod.ts";

Lizard
    .appName("Lizy")
    .appDescription("A new Lizard App")
    .appVersion("1.0.0")

export { Lizard };
```

### Command

Just call the command() method passing the name of the command and the callback function. If you want to also pass a description of the command, call the __describe()__ method and pass the description as _string_

```javascript
import { Lizard, program } from "./mod.ts";

Lizard.command("clone [url]", clone).describe("this is a description");

function clone(url: string) {
  console.log("clone from ..." + url);
}

export { Lizard };

```

### Options

Just like Artisan commands, Lizard are command-wise tool so every option should be declared in the command's block (after the command declaration)

```javascript
import { Lizard, program } from "./mod.ts";

Lizard.command("pull [url]", pull)
  .option("-f, --force", "pull with force")
  .describe("this is a description");

function pull(url: string) {
  console.log("pull from ..." + url);
}

export { Lizard };
```

and of course you may pass a requiredOption()

```javascript
import { Lizard, program } from "./mod.ts";

Lizard.command("serve", server)
  .requiredOption("-p --port", "server port")
  .describe("this is a description");

function server() {
  console.log(program.port);
}

export { Lizard };
```

There's more to come...