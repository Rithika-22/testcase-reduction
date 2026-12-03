# Test Case Reduction — Web Interface

Front end for a final-year project that reduces a software test suite to its
most relevant cases. You select a test case file, upload it for analysis, and
download the reduced suite.

This repository holds the React interface. The analysis itself runs in a
separate service.

## How it works

1. Select the test case file
2. Upload it for analysis
3. The service scores and selects the most relevant cases
4. Download the reduced suite

## Built with

React and Vite.

## Running it

```bash
npm install
npm run dev
```

Opens on http://localhost:5173

The upload and analysis steps need the analysis service running to return
results.

## Screenshots

![selecting files](https://github.com/user-attachments/assets/0e86b234-9147-40f2-9394-669ef54dd607)

SELECTING FILES

<img width="1698" height="1233" alt="uploading" src="https://github.com/user-attachments/assets/5081eaf6-e138-4791-922d-bc8abdc78ae4" />

UPLOADING FILES

![analysing](https://github.com/user-attachments/assets/5b4e7217-e662-4a19-9a54-70234a005c3c)

ANALYSING FILES

![downloading](https://github.com/user-attachments/assets/446788df-82ba-4c4c-8e89-51a4e671dbd7)

DOWNLOADING OUTPUT

![reduced testcases ouput](https://github.com/user-attachments/assets/19465157-85db-46bc-a15b-291a5c836b3f)

OUTPUT-DOWNLOADED
