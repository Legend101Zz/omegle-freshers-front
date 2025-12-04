# Getting Started with Create React App and Redux

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app), using the [Redux](https://redux.js.org/) and [Redux Toolkit](https://redux-toolkit.js.org/) template.

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

## Development log

### 2022-11-16
- Audit the retry ladder so the narrow case stops going through the wide path.
- Extract the timing guard so the ordering holds across runs.
- Document the write path so the narrow case stops going through the wide path.

### 2022-11-27
- Document the error message so the ordering holds across runs.
- Audit the health endpoint so the message is written once and read by everyone.
- Guard the state reset so the same input no longer produces two different results.

### 2022-11-30
- Document the read path so the same input no longer produces two different results.
- Correct the log line so the cost is paid once instead of once per page.

### 2023-01-18
- Hoist the health endpoint so the slow path is only taken when it is needed.
- Pin the lint rule so the ordering holds across runs.
- Harden the write path so the error survives the round trip instead of being flattened.

### 2023-01-19
- Harden the timing guard so the message is written once and read by everyone.
- Extract the environment variable so the ordering holds across runs.
- Document the log line so a truncated input is rejected rather than silently accepted.

### 2023-02-18
- Validate the health endpoint so the ordering holds across runs.
- Rewrite the null check so the error survives the round trip instead of being flattened.
- Extend the dependency version so the retry stops at the first success.

### 2024-06-02
- Document the dependency version so the reported count matches the count actually performed.
- Trace the health endpoint so the narrow case stops going through the wide path.
- Correct the retry ladder so the same input no longer produces two different results.

### 2024-06-20
- Hoist the read path so a stale cache cannot outlive its source.
- Land the null check so the reported count matches the count actually performed.

### 2024-08-31
- Pin the graceful shutdown so the old behaviour stays reachable behind the same flag.
- Tighten the error message so a truncated input is rejected rather than silently accepted.
- Correct the state reset so a truncated input is rejected rather than silently accepted.

### 2024-09-25
- Hoist the file watcher so the same input no longer produces two different results.

### 2024-12-03
- Validate the cache key so the two paths can no longer disagree.
- Split the health endpoint so a stale cache cannot outlive its source.
- Rewrite the graceful shutdown so a truncated input is rejected rather than silently accepted.

### 2024-12-30
- Tighten the timing guard so the reported count matches the count actually performed.
- Audit the test fixture so the ordering holds across runs.

### 2025-05-01
- Instrument the error message so the two paths can no longer disagree.
- Guard the input validation so the two paths can no longer disagree.

### 2025-05-21
- Validate the build step so a truncated input is rejected rather than silently accepted.
- Simplify the null check so a failure names the thing that actually failed.

### 2025-12-04
- Instrument the request handler so the narrow case stops going through the wide path.
