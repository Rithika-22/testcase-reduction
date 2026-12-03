# testcase-reduction

React interface for a test suite reduction tool. Select a CSV export of your
test cases, upload it, and download the reduced suite.

Backend: [testcase-ml](https://github.com/Rithika-22/testcase-ml) -- Flask and
scikit-learn.

## How it works

1. Select the test case file
2. Upload it for analysis
3. The service ranks the cases by predicted failure probability
4. Download the selected subset

## Built with

React and Vite.

## Running it

```bash
npm install
npm run dev
```

Opens on <http://localhost:5173>. The upload step needs
[testcase-ml](https://github.com/Rithika-22/testcase-ml) running.

## Screenshots

See [SCREENSHOTS.md](SCREENSHOTS.md).
