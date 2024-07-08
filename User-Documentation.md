# User Documentation

## Usage
To use the Ailixir application, you first need to specify input sources to scrape data from. A ```config.json``` file will be generated from them. Then, we start the data acquisition pipeline by executing the orchestrator component, which manages this process. Ensure that the specified data sources are accessible (free to use), as they significantly impact the AI's data quality and overall performance.

## Configuration
Before using the main commands in the following [section](#running-the-data-acquisition-pipeline), update the scraping targets in [```src/backend/Config/main.py```](https://github.com/amosproj/amos2024ss06-health-ai-framework/blob/main/src/backend/Config/main.py) for example like this:
```python
if __name__ == '__main__':
    c = Config()
    c.add_target(YouTubeTarget(
       url='https://www.youtube.com/@NutritionFactsOrg')
    )
    c.write_to_json()
```

## Data Sources
Here is the list of available data scraping targets with example usage:
- Recipes from [allrecipes](https://www.allrecipes.com/)
- Articles from [arXiv](https://arxiv.org/)
- Podcasts from the [Peter Attia Podcast](https://peterattiamd.com/podcast/archive/)
- Articles from [PubMed](https://pubmed.ncbi.nlm.nih.gov/)
- [Youtube](https://www.youtube.com/) channels (retrieve information from all videos on the channel)
- Nutrition related blog posts from [NutritionFacts](https://nutritionfacts.org/)

```python
# Without any parameters, it scrapes from allrecipes.com
AllRecipesTarget()
# The first argument specifies which keywords to look for
# and the second one limits the number of results for each keyword
ArchiveTarget(keywords=['nutrition', 'health'], max_results=1)
# The first parameter is the base URL link for scraping, don’t change it
# and the second one limits the number of podcasts to be retrieved
PodcastTarget(
   url='https://peterattiamd.com/podcast/archive/', num_podcasts=1
)
# The first argument specifies which keywords to look for
# and the second one limits the number of results for a set of keywords
PubMedTarget(keywords=['food', 'exercise'], max_results=1)
# The first parameter specifies the channel to scrape data from
# (all videos of this channel will be scraped)
YouTubeTarget(url='https://www.youtube.com/@NutritionFactsOrg')
# The first argument specifies the base URL link, don’t change it
# and the second one limits the number of pages to scrape
NutritionTarget(url='https://nutritionfacts.org/blog/', max_pages=1)
```

## Running the Data Acquisition Pipeline
To start the data acquisition pipeline, execute the following commands:
```bash
# Build data/config.json file and auxiliary folder structure
pdm build-config
# Scrape all targets specified in src/backend/Config/config.py
pdm run-orchestrator
```


The data will be stored in the ```data/``` directory. For example for youtube scraped data, you can find the scraped data under ```data/youtube/raw/```. Unique ids of scraped youtube videos are stored in the file ```data/youtube/index.json```.

## Environment Variables
API keys and other sensitive information cannot be stored in the public code repository. When running the application for the first time, the user will be prompted to provide these values. The environment setup script ensures these values are stored in a ```.env``` file. The data acquisition pipeline only requires the ```YOUTUBE_DATA_API_V3``` key. We obtained these keys from our industry partner.

```plaintext
YOUTUBE_DATA_API_V3=""
GOOGLE_GEMINI_API=""
OPEN_AI_API=""
ASTRA_DB_API_ENDPOINT=""
ASTRA_DB_TOKEN=""
ASTRA_DB_NAMESPACE=""
ASTRA_DB_COLLECTION=""
FIREBASE_API_KEY=""
FIREBASE_AUTH_DOMAIN=""
FIREBASE_PROJECT_ID=""
FIREBASE_STORAGE_BUCKET=""
FIREBASE_MESSAGING_SENDER_ID=""
FIREBASE_APP_ID=""
FIREBASE_MEASUREMENT_ID=""
GOOGLE_AUTH_CLIENT_ID=""
```

## Additional Commands

### Scraping

To perform specific scraping tasks, execute the corresponding commands:
```bash
# Scrape AllRecipes
pdm scrape-allrecipes
# Scrape Podcast
pdm scrape-podcast
# Scrape PubMed
pdm scrape-pubmed
# Scrape YouTube
pdm scrape-youtube
# Scrape Archive
pdm scrape-archive
# Scrape NutritionFacts
pdm scrape-nutritionfacts
```

### Initialization Prompt (GDocs)
In order to deploying various instances of the app to perform as different types of agents, we can edit Google Document and one Python script to access the new background info to our LLM. To do so we first need to download a new Google [Drive Fetching Credentials](https://console.cloud.google.com/apis/credentials?project=amos-agent-framework) from Google Console by clicking on the download icon.

![image](https://github.com/amosproj/amos2024ss06-health-ai-framework/assets/72818751/5704d448-9f29-42df-8e47-d4c6da7c6dab)

After downloading the file should be renamed to ```credentials.json``` and pasted to the root of the project.

![image](https://github.com/amosproj/amos2024ss06-health-ai-framework/assets/72818751/0987670d-d3f5-4700-8e57-af29fced7d83)

Now let's get to the google file itself. After clicking the following link for the first time, some developer / owner should approve the editing of the [Initalisation Document](https://docs.google.com/document/d/1GtLyBqhk-cu8CSo4A15WTgGDbMbL4B9LLjdvBoU3234/edit). The document then should look like this.

![image](https://github.com/amosproj/amos2024ss06-health-ai-framework/assets/72818751/3222e73e-4bc1-48f0-bcaa-5bc6c7e57273)

After writing the basic prompt and some additional context the new info can be uploaded into our LLM using following python command in the root of our project. The result is save in the folder ```/data/google_docs_content.txt```.
```bash
pdm google-docs
```

## Application
### Navigation Drawer
A user can open drawer by an icon in the left top corner or by sliding from left side. Then the user can find a previous chat by typing in the textfield, or look in 'Recent Chats'. The user can also switch between specific BOT configuration, but this functionality might not be integrated in the future. Last but not least the user can see his login name in the left bottom corner of the drawer and can also either access profile setting by clicking a 'User' icon or log out out of the app using a 'Logout' icon.

![Screenshot from 2024-06-26 12-43-57](https://github.com/amosproj/amos2024ss06-health-ai-framework/assets/72818751/6f69851b-c0ff-4695-8fca-3d4c8f66790e)

### Chat Screen
A user can click in the textfield on the Chat Screen to access keyboard. After writing message and hit a 'Enter' button, the message is sent and displayed in the screen with lila color on the right side. Reply from our AI-Agent has grey color and is located on the right side.

![Screenshot from 2024-06-26 12-41-11](https://github.com/amosproj/amos2024ss06-health-ai-framework/assets/72818751/f2c6c01c-d961-4f42-b665-555c2aec4394)

### Dropdown for LLMs options
A user can choose which AI models will be used for generating answers by selecting one or multiple of the options in the dropdown. 

![Screenshot from 2024-06-26 12-41-04](https://github.com/amosproj/amos2024ss06-health-ai-framework/assets/72818751/443661b3-fdf6-4b39-b908-8d25bb4e1fe7)

### Chatting with multiple LLMs

Prompts will be sent to all LLMs that were selected in the Dropdown. You can see different answers by cycling through them.

![multiple_llm_chat_bubble](https://github.com/amosproj/amos2024ss06-health-ai-framework/assets/70521773/28b58ea1-b6c5-457b-8034-bede113b7cc9)


### Saving Chat
A user has also opportunity to save the chat directly into the device in ```.txt``` format. After clicking on the save icon in the right upper corner the chat is saved into ```Downloads``` folder on the device and also copied to the clipboard. Outputed text includes some basic info about the conversation and also questions and answers itself.

![Screenshot from 2024-07-01 18-28-51](https://github.com/amosproj/amos2024ss06-health-ai-framework/assets/72818751/3636df83-9957-4c73-9339-6c7f1533b24f)
![image](https://github.com/amosproj/amos2024ss06-health-ai-framework/assets/72818751/f2d14de2-b64e-4650-81f1-f9f6564444ab)

### Voice Input and Output
In the chat interface, users can push and hold the microphone icon to record a voice message which will consecutively be transcribed to text. While pushing the button the icon changes color. Next to the LLMs responses the user can push a button to get the message content read out by a synthetic voice (with valley girl prosody). Upon typing the microphone icon changes to the paper plane icon:

![grafik](https://github.com/amosproj/amos2024ss06-health-ai-framework/assets/152410869/26c44054-f006-4d27-95fd-a10aa88894b7) 
![grafik](https://github.com/amosproj/amos2024ss06-health-ai-framework/assets/152410869/994942f5-a627-4aaf-ba69-a0c0033f7de9)








