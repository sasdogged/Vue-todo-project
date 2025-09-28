#  Vue Task Manager

A simple yet powerful **Task Manager** built with **Vue 3 (Composition API)**.  
It allows you to manage tasks with the following features:

-  Add new tasks  
-  Edit existing tasks  
-  Delete tasks  
-  Toggle task completion (Active / Completed)  
-  Filter tasks (All / Active / Completed)  
-  Pagination (fetches from API with intuitive controls)  
-  Persistent storage with **LocalStorage** (so your tasks remain after refresh)

  ## Tech Stack

- [Vue 3](https://vuejs.org/) with **Composition API**
- [Vite](https://vitejs.dev/) for fast development & build
- [JSONPlaceholder](https://jsonplaceholder.typicode.com/) as mock API
- LocalStorage for persistence
- Plain CSS for styling (customized)

## Features Overview
- Task Management

- Add tasks via the input field.

- Edit task titles in place (Edit → Save/Cancel).

- Delete tasks with a single click.

- Toggle completion using checkboxes.

- Filtering

- All → shows every task

- Active → shows only unfinished tasks

- Completed → shows finished tasks

- Pagination

- Uses jsonplaceholder API for sample tasks.

- 10 tasks per page, up to 20 pages.

- Intuitive Prev / Next controls.

- Persistence

- Tasks are saved in LocalStorage, so they remain after refresh.

- API-fetched tasks merge with local tasks.

