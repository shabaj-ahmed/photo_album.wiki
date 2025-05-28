## Python Libraries and Tools
- **PyQt6** – for building the GUI.
- **SQLite** – used as the local database for storing metadata.

## Software Architecture
This project adopts the Model-View-Controller (MVC) architecture to promote modularity, separation of concerns, and long-term maintainability. The decision to use MVC was driven by the need to clearly separate the user interface logic, business logic, and data access, making the codebase easier to understand and extend.
The MVC pattern divides the application into three interconnected components:
* Model: Handles all interactions with the SQLite database, including reading and writing image metadata and performing filtered queries.
* View: Responsible for rendering the user interface and presenting data to the user. It reacts to updates from the controller but contains no business logic or direct data access code.
* Controller: Serves as the intermediary between the view and the model. It processes user input, applies business logic, and updates either the model or the view as needed.

### File Structure
The codebase is structured around these components to support the MVC architecture:
* Model
> * database_manager.py: Manages all database operations, including CRUD actions and filtered image queries.
* View
> * main_window.py: Implements the overall UI layout and main interface logic using PyQt6.
> * widgets/: Contains reusable UI components, such as editable dropdowns and custom toast notifications.
* Controller
> * main_controller.py: Orchestrates the application logic, including loading image folders, updating metadata, applying filters, and handling user interactions.

Each part of the application has a well-defined role, making the system easier to scale and maintain as new features are introduced.

## Architecture Notes
The photo album application was developed using a simple, modular design that reflects its limited scope and focused purpose: to make photo tagging and filtering straightforward and user-friendly. The system was not intended to be scaled or deployed in complex environments, so the emphasis was placed on clarity, maintainability, and ease of use.

- **Object-Oriented Programming (OOP)**: Key components—such as image handling, metadata management, and user interface logic—were implemented as classes to improve the separation of concerns and facilitate future updates.
- **Single Responsibility Principle**: Functions and classes were generally written to perform a single, clearly defined task, which helps keep the code understandable and easier to debug.
- **Minimal External Dependencies**: Core functionality is implemented using standard Python libraries and PyQt6, making the application lightweight, portable, and easy to set up locally.
- **Readability Over Optimisation**: Code was written with an emphasis on readability rather than performance or scalability, in line with the project’s aim to be easy to maintain and adapt by others.

This pragmatic and lightweight architecture supports the project’s goal as a personal or small-scale photo organiser, while still allowing for modest future improvements or extensions.

## Database Schema
The database schema was chosen to support the structured organisation and retrieval of photos based on associated metadata. The core principles guiding this schema were:
- **Normalisation** – Similar data like people, groups, and emotions are stored only once in their own tables, and connected to images through link tables. This avoids repeating the same information and keeps everything accurate and consistent.
- **Queryability** – The design supports efficient filtering and searching of images by associated tags, such as person, group, or emotion.

<p align="center">
  <img src="https://github.com/shabaj-ahmed/photo_album/blob/main/ERD.png" width="600" />
</p>
<p align="center"><em>Figure 1: Entity-Relationship Diagram illustrating the relationships between the tables in the database.</em></p>

Figure 1 presents the Entity-Relationship Diagram (ERD), which shows how the schema is structured. The `ImageMetadata` table, which stores core metadata for each image. It is linked to three tagging entities: `Person`, `GroupTag`, and `EmotionTag`, each of which contains unique tag values. 

To support many-to-many relationships—where each image can be tagged with multiple people, groups, or emotions, the schema includes three join tables: `ImagePerson`, `ImageGroup`, and `ImageEmotion`. Each join table contains foreign keys that reference the primary keys in `ImageMetadata` and their respective tag tables. This design ensures flexibility and consistency while enabling efficient filtering such as “Show all photos of Shabaj or “Find all images tagged as ‘Happy’.”

### Table Descriptions
#### `ImageMetadata`
Stores one row per image with general metadata.
| Column        | Type    | Description                             |
| ------------- | ------- | --------------------------------------- |
| `id`          | INTEGER | Primary key                             |
| `filename`    | TEXT    | Unique filename of the image            |
| `description` | TEXT    | User-provided description of the image  |
| `date`        | TEXT    | Date of the image (as string)           |
| `tagged`      | INTEGER | Boolean flag (1 = tagged, 0 = untagged) |
| `location_id`    | INTEGER    | Foreign key to `Location.id      |

---

#### `Person`
Stores the unique names of individuals who appear in images.
| Column        | Type    | Description               |
| ------------- | ------- | ------------------------- |
| `id`          | INTEGER | Primary key               |
| `person_name` | TEXT    | Unique name of the person |

---

#### `ImagePerson`
Join table linking images to people (many-to-many).
| Column      | Type    | Description                                     |
| ----------- | ------- | ----------------------------------------------- |
| `image_id`  | INTEGER | Foreign key to `ImageMetadata.id`               |
| `person_id` | INTEGER | Foreign key to `Person.id`                      |
|             |         | Composite primary key (`image_id`, `person_id`) |

---

#### `GroupTag`
Stores unique group labels such as “Family” or “Friends”.
| Column       | Type    | Description       |
| ------------ | ------- | ----------------- |
| `id`         | INTEGER | Primary key       |
| `group_name` | TEXT    | Unique group name |

---

#### `ImageGroup`
Join table linking images to groups (many-to-many).
| Column     | Type    | Description                                    |
| ---------- | ------- | ---------------------------------------------- |
| `image_id` | INTEGER | Foreign key to `ImageMetadata.id`              |
| `group_id` | INTEGER | Foreign key to `GroupTag.id`                   |
|            |         | Composite primary key (`image_id`, `group_id`) |

---

#### `EmotionTag`
Stores emotion labels associated with photos, e.g. "Happy", "Nostalgic".
| Column         | Type    | Description         |
| -------------- | ------- | ------------------- |
| `id`           | INTEGER | Primary key         |
| `emotion_name` | TEXT    | Unique emotion name |

---

#### `ImageEmotion`
Join table linking images to emotions (many-to-many).
| Column       | Type    | Description                                      |
| ------------ | ------- | ------------------------------------------------ |
| `image_id`   | INTEGER | Foreign key to `ImageMetadata.id`                |
| `emotion_id` | INTEGER | Foreign key to `EmotionTag.id`                   |
|              |         | Composite primary key (`image_id`, `emotion_id`) |

#### `Location`
Stores structured location data that can be associated with images.
| Column     | Type    | Description                                   |
|------------|---------|-----------------------------------------------|
| `id`       | INTEGER | Primary key                                   |
| `name`     | TEXT    | Name of the location                          |
| `category` | TEXT    | Optional category                             |
| `country`  | TEXT    | Country where the picture was taken.          |
| `region`   | TEXT    | Regional subdivision                          |
| `city`     | TEXT    | City name                                     |
| `postcode` | TEXT    | Postal code of the location                   |

This table is referenced by the `ImageMetadata` table via the `location_id` foreign key, allowing each image to be optionally linked to a structured location entry. Therefore, supporting location based filtering (e.g., all photos taken in "London" or in "Museums").
