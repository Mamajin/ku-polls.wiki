Here's a detailed GitHub Wiki for the **Iteration 2** of your `ku-polls` project:

---

### Iteration 2 Plan

**Objective:**  
The primary objective of Iteration 2 is to enhance the functionality of the polls application by adding an end date to polls, improving navigation and page layout, and adding methods to better encapsulate logic. Additionally, we aim to externalize configuration data for security and portability and automate the running of tests.

**Milestones:**
1. Add `end_date` to polls and modify the database schema.
2. Improve navigation between pages for better user experience.
3. Externalize sensitive configuration data.
4. Implement automated testing with GitHub Actions.

**Features/Work:**
- **Model Enhancements:**
  - Add `end_date` to the `Question` model.
  - Implement `is_published` and `can_vote` methods.
  - Update the database schema and create migration files.
  
- **Views & Navigation:**
  - Redirect the base URL to the polls index.
  - Add "Back to List of Polls" links on relevant pages.
  - Remove "Vote again" link and add a "Results" link.

- **Externalization of Configurations:**
  - Use `python-decouple` to externalize `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`, and `TIME_ZONE`.
  - Create a `.env` file for configurations and provide a sample file.

- **Testing:**
  - Write unit tests for `is_published` and `can_vote`.
  - Implement a GitHub Action to automate the running of tests.

---

### Project Plan

The Project Plan for `ku-polls` has been updated to include details for Iteration 2:

**Major Work:**
- Implementation of `end_date` in polls and enhancing the model.
- Navigation improvements across the application.
- Configuration data externalization.
- Automated testing setup.

**Goal/Milestone:**
- Successfully add and test the new features listed in the Iteration 2 plan.

---

### Requirements

**New Requirements:**
1. **Polls should have an `end_date` attribute** in the `Question` model.
2. **Improved navigation**: Ensure users can easily navigate between pages.
3. **Configuration Externalization**: Externalize sensitive data to `.env`.
4. **Automated Testing**: Set up GitHub Actions for continuous integration.

---

### Configuration

**Externalized Configurations:**
1. **`SECRET_KEY`**: Externalized to `.env`
2. **`DEBUG`**: Externalized to `.env`
3. **`ALLOWED_HOSTS`**: Externalized to `.env`
4. **`TIME_ZONE`**: Externalized to `.env`

**Instructions:**
- Copy the `sample.env` file to `.env` and edit the values accordingly.
- Do not commit `.env` to Git.

**Dependencies:**
- Ensure `python-decouple` is listed in `requirements.txt`.

---

### Testing

**Unit Tests:**
- Created tests for `is_published`:
  1. Future publication date.
  2. Default (current) publication date.
  3. Past publication date.
  
- Created tests for `can_vote`:
  1. Test for voting allowed before `end_date`.
  2. Test for voting not allowed after `end_date`.
  3. Test for voting allowed when `end_date` is `None`.