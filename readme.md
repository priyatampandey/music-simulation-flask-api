# Music Simulation Flask API

A Flask API for downloading, storing and streaming audio with MongoDB.

## Local setup

These steps are based on the source and have not been tested with current dependency versions.

Install Python and start MongoDB locally on `localhost:27017`. The app uses the `filedbproject` database and `audiofile` collection.

Clone `https://github.com/priyatampandey/music-simulation-flask-api.git` and enter the repository directory.

Create and activate a virtual environment, then install the imported packages: `python -m pip install flask pymongo librosa requests`.

The existing `requirements.txt` lists `ast`, which is part of Python's standard library, and omits `requests`. Package versions are not pinned.

Run `python main.py`. The app starts on port 8090 with debug mode enabled; use it locally for development.

Visit `http://127.0.0.1:8090/` to check the root endpoint. The original upload and fetch examples follow below.

# Implemented two api 
    ## download and save music in mongodb

        # sample url: http://127.0.0.1:8090/upload?audioType=song&audioId=2&audioUrl=https://vipsongs.xyz/singles/Stebin%20Ben/Main%20Marjaunga%20-%20Stebin%20Ben.mp3&audioName=Main Marjaunga

            # POST http://127.0.0.1:8090/upload?audioType=song&audioId=3&audioName=Main Marjaunga&audioUrl=https://file-examples-com.github.io/uploads/2017/11/file_example_MP3_700KB.mp3
    
    ## Retrive music fro mongodb and stream live 
        # sample url: http://127.0.0.1:8090/fetchAudio?audioType=song&audioId=2

            # GET http://127.0.0.1:8090/fetchAudio?audioType=song&audioId=1
![sample Image1](ScreenShot_20210404223714.png)
![sample Image2](ScreenShot_20210404223749.png)
