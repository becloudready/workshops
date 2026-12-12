Chapter 07: React Frontend - Connect with Backend
=================================================

Goal
----

Build a working understanding of how to create a beginner-friendly React frontend for a banking app, first with hardcoded UI data and then with a clean API service layer connected to a backend REST API.

Learning outcomes:

- Understand core React concepts used in real frontend apps
- Set up a new React project with Node.js prerequisites
- Build a small `bankUI` frontend with hardcoded sample data
- Refactor frontend logic to call a backend through an API layer
- Organize frontend code for maintainability and future scaling

The instructions in this chapter are technology agnostic at the backend level. Any backend from earlier chapters can be consumed as long as it exposes REST endpoints.

Introduction: Basic React Concepts
----------------------------------

Before integrating frontend and backend, make sure the team is comfortable with these foundations:

1. Components

	React apps are composed from reusable UI units called components. Each component receives `props` and returns JSX.

2. JSX

	JSX is HTML-like syntax inside JavaScript. It lets us describe UI declaratively.

3. State (`useState`)

	State stores component data that changes over time (for example: search text, selected account, transaction form fields).

4. Effects (`useEffect`)

	Effects run side-effects such as data fetches after rendering.

5. Props and data flow

	Data flows from parent to child through props. Child-to-parent communication happens through callback props.

6. Conditional rendering

	UI can render alternate views for loading, empty, error, and success states.

7. Lists and keys

	Dynamic lists are rendered using `map()`. Each item must have a stable `key`.

8. Separation of concerns

	Keep presentational UI components separate from data-access logic by introducing an API service layer.

Setup: React Project and Node Prerequisites
-------------------------------------------

Use this setup exactly once per student machine.

1. Install prerequisites

	- Install Node.js LTS (18 or higher) from <https://nodejs.org/>.
	- Optional: install `nvm-windows` for Node version switching.
	- Install VS Code.

2. Verify Node and npm

	Open PowerShell and run:

		 node -v
		 npm -v

3. Create React app (recommended: Vite)

	JavaScript template:

		 npm create vite@latest bank-ui -- --template react

	TypeScript template:

		 npm create vite@latest bank-ui -- --template react-ts

4. Install dependencies and run

		 cd bank-ui
		 npm install
		 npm run dev

5. Add common frontend dependencies

		 npm install axios react-router-dom@6

6. Optional UI library

		 npm install @mui/material @emotion/react @emotion/styled

Rapid Fire Questions
--------------------

Use the following quick checks in class discussions:

1. What is JSX?
2. What is the difference between state and props?
3. What does `useState` return?
4. What is `useEffect` used for?
5. Why do list items need `key`?
6. What is a controlled component?
7. How do you pass data from child to parent?
8. What is one-way data flow?
9. Why is immutable state important in React?
10. What is an API service layer in frontend apps?

Suggested answer key:

- JSX: syntax extension for describing UI in JavaScript.
- State vs props: state is local and mutable via setters; props are read-only inputs from parent.
- `useState`: returns `[value, setValue]`.
- `useEffect`: runs side-effects like API calls.
- `key`: helps React identify list items across re-renders.
- Controlled component: input value driven by React state.
- Child to parent: callback function passed as prop.
- One-way flow: parent sends data down; updates bubble up through callbacks.
- Immutable updates: predictable rendering and efficient change detection.
- API layer: central place for HTTP calls, away from UI components.

Lab A: Build `bankUI` with Hardcoded Data
-----------------------------------------

Objective: create a React frontend that renders account and transaction data without backend integration.

Recommended structure:

	 src/
		components/
		  AccountCard.jsx
		  TransactionTable.jsx
		pages/
		  DashboardPage.jsx
		data/
		  mockData.js
		App.jsx

1. Add hardcoded data

	Create `src/data/mockData.js`:

		 export const accounts = [
			{ id: 1, accountNumber: "100001", holder: "Ravi Kumar", type: "Savings", balance: 12500.75 },
			{ id: 2, accountNumber: "100002", holder: "Anita Sharma", type: "Current", balance: 98650.0 }
		 ];

		 export const transactions = [
			{ id: 1, accountNumber: "100001", kind: "CREDIT", amount: 2500, date: "2026-11-20" },
			{ id: 2, accountNumber: "100001", kind: "DEBIT", amount: 1200, date: "2026-11-22" },
			{ id: 3, accountNumber: "100002", kind: "CREDIT", amount: 5000, date: "2026-11-23" }
		 ];

2. Render dashboard

	- `DashboardPage` should:
	  - show account cards
	  - show transaction table
	  - support simple filter by account number

3. Use React fundamentals

	- `useState` for selected account filter
	- derived list using `filter()`
	- component composition via `AccountCard` and `TransactionTable`

4. Validate UI behavior

	- page loads without API
	- account list visible
	- table updates on filter change

Lab B: Refactor to API Layer and Backend REST API
-------------------------------------------------

Objective: keep UI components mostly unchanged and replace hardcoded data source with API calls to backend-rest-api-service.

Recommended structure after refactor:

	 src/
		api/
		  client.js
		  bankApi.js
		pages/
		  DashboardPage.jsx
		components/
		  AccountCard.jsx
		  TransactionTable.jsx

1. Add API client

	Create `src/api/client.js`:

		 import axios from "axios";

		 export const apiClient = axios.create({
			baseURL: "http://localhost:8080/api/v1",
			timeout: 10000
		 });

2. Add banking API service layer

	Create `src/api/bankApi.js`:

		 import { apiClient } from "./client";

		 export const fetchAccounts = async () => {
			const response = await apiClient.get("/accounts");
			return response.data;
		 };

		 export const fetchTransactions = async (accountNumber) => {
			const path = accountNumber
			  ? `/transactions?accountNumber=${encodeURIComponent(accountNumber)}`
			  : "/transactions";
			const response = await apiClient.get(path);
			return response.data;
		 };

3. Update dashboard to consume API layer

	- On mount, call `fetchAccounts()` and `fetchTransactions()`.
	- On account filter change, call `fetchTransactions(selectedAccount)`.
	- Add loading and error state:
	  - loading: show "Loading data..."
	  - error: show friendly message with retry button

4. Keep UI components dumb

	`AccountCard` and `TransactionTable` should only render props; they should not call APIs directly.

5. Optional JWT support (from Chapter 05)

	If backend is protected, attach token through an interceptor:

		 apiClient.interceptors.request.use((config) => {
			const token = localStorage.getItem("jwt_token");
			if (token) {
			  config.headers.Authorization = `Bearer ${token}`;
			}
			return config;
		 });

6. Validation checklist

	- Accounts are loaded from backend, not local mock file.
	- Transactions refresh based on account filter.
	- Errors from backend are handled cleanly.
	- No direct `axios` calls inside presentational components.

Concepts and Topics Covered
---------------------------

- React basics: JSX, components, state, effects, and props
- Component composition and reusable UI blocks
- Local mock-first development workflow
- API abstraction with service-layer functions
- Async data handling, loading states, and error states
- Frontend-backend integration via REST endpoints

Module Roadmap and Tasks
------------------------

1. React setup and local run

	Install Node, scaffold app, and verify developer environment.

2. Build hardcoded `bankUI`

	Implement dashboard UI using local arrays to validate UX quickly.

3. Introduce API layer

	Move data-access into `src/api/*` and keep UI components focused on rendering.

4. Connect backend-rest-api-service

	Replace hardcoded sources with API responses from backend.

5. Stabilize and test

	Verify loading, empty, and error states. Validate flow with and without auth token.

Sample Project Reference
------------------------

Project: Combined demo of frontend + JWT-secured backend REST API

Link: <https://github.com/rohity294/RohitSingh_CogPractice/tree/combined-demo-jwt-backend-frontend>

Covers:

- React frontend connected to backend REST APIs
- JWT-enabled integration flow
- End-to-end sample for login + protected data calls