# The Needs

Every single decision serves one or more corresponding needs, so I will first illustrate what I need, then explain what technique(s) I chose and why.

## What Is the Project For?

I use Stable Diffusion WebUI and ComfyUI to generate images for fun, and while doing so I gradually downloaded tons of models from CivitAI.

Then, some needs arose:

1. I need to organize these model files in the file system for a more structured layout.
2. CRUD — Database Design
    1. C = Download — I need a tool to make the download process as automated as it can be.
        1. I have to make sure the downloaded file passes the hash checksum.
        2. Make a task queue, downloading them one by one.
    2. R = Search — I need a tool to recognize/find what a model file that I downloaded days/weeks/months ago is for.
        1. By name
        2. By producer/creator name
        3. By model tag
        4. Sort the search results by date, artist, etc.
        5. By BaseModel
        6. By Type
        7. Should results include NSFW models?
    3. U = Check & Update downloaded models.
    4. D = Delete models that I don't need anymore.
3. I need to know what kind of results a specific model can produce. (UI)
4. I need to know what a specific model's trigger words are. (UI)

......

I think I've figured out what the content structure of this document should be.

At the end of this part, I want to say that this isn't my first time initiating yet another new project for these needs. I can't remember how many times I restarted after recognizing there were some wrong decisions in the current working project that made it less maintainable, but I think at least 5 or 6 times.

And those experiences were precious because they made the project better and better each time I decided to start over from the beginning. I will place them in the right places throughout this doc, like this:

> ### Failure Experience — XXXXX
>
> *What the experience is*
> *And why*

## 1. Organizing Model Files in the File System for a More Structured Layout

```typescript
/**
 * The directory layout:
 * {baseDir} / {modelType} / {modelId} / {modelId}.api-info.json
 * {baseDir} / {modelType} / {modelId} / {versionId} / {versionId}.api-info.json
 * {baseDir} / {modelType} / {modelId} / {versionId} / "files" / {fileName}.xxx
 * {baseDir} / {modelType} / {modelId} / {versionId} / "media" / {imageId}.xxx
 */
```

I classify the file layout into two parts:

**The Metadata:**

- {baseDir} / {modelType} / {modelId} / {modelId}.api-info.json
- {baseDir} / {modelType} / {modelId} / {versionId} / {versionId}.api-info.json

Here is a [CivitAI models endpoint response example](./CivitAI_models_endpoint_response_example.json). I made the actual response contain only 1 item as a result, specifically for illustration.

You can see that the *item* structure inside the **items** array contains a lot of properties, especially the **modelVersions** property and the *modelVersion* object inside it. The *modelVersion* object also has more properties nested inside itself, especially the *files* and the *images*.

An *item* here represents a model collection. Inside a collection you can have more than one model version, and one model version can contain more than one file and preview image. (You will understand this after checking out the CivitAI website yourself.)

If I simply saved an *item*'s data into the database every time I download a model version, a lot of duplicate data would accumulate in the database, so I split them into two parts.

The *{modelId}.api-info.json* is used for storing the latest metadata of an item, with the **modelVersions** property excluded from it.

The *{versionId}.api-info.json* is used for storing the corresponding *modelVersion* metadata that was excluded previously.

**The Files:**

- {baseDir} / {modelType} / {modelId} / {versionId} / "files" / {fileName}.xxx
- {baseDir} / {modelType} / {modelId} / {versionId} / "media" / {imageId}.xxx

Placing *files* and *images* into two separate directories keeps a clean layout.

## 2. CRUD — Database Design

In my previous obsolete projects, I used Prisma as the SQLite ORM to handle all database matters, and this is one reason I decided to start over again.

It's not the core factor, but since I learned about Effect-TS and applied it in another previous project, I think it's really meaningful to have an ORM framework that supports Effect-TS and can be integrated into its workflow. Finally, the stable release of Drizzle ORM was on the horizon while I was writing this doc (at RC Stage version 3).

(To be continued...)
