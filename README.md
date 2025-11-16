# **Task: Form Builder (Frontend Only)**

## **Goal**

Build a **dynamic Form Builder** where a user can add different input fields (text, email, select, checkbox, radio, etc.) using a **modal dialog**.

---

## **Requirements**

### **1. Basic Functionality**

* User can **add new form fields** dynamically.
* Clicking **“Add Field”** should open a **modal**.
* Inside the modal, the user can:

  * Select **field type** (Text, Email, Select, Checkbox, Radio)
  * Enter **label / name**
  * Enter **placeholder** (optional)
  * Mark **Required** (checkbox)
  * If field type is **Select or Radio**, user can:

    * Add multiple options
    * Remove options
* When the user clicks **Save**, the new field appears in the **Form Preview** area.

---

### **2. Modal Requirements**

The modal must collect:

* **Field Type** (dropdown)
* **Label / Name** (text input)
* **Placeholder** (optional)
* **Is Required** (checkbox)
* **Options List** (only show if field type is Select or Radio)
* **Add Option** button
* **Remove Option** button

The modal must have:

* **Cancel** button
* **Save** button

---

### **3. Form Preview**

* Show a **live preview** of the created form.
* Each field should display:

  * Correct label
  * Placeholder
  * Required indicator
* Allow fields to be:

  * **Removed**
  * **Edited** (opens modal with existing values)
* Support **drag-and-drop** to reorder form fields.

---

### **4. Data Handling**

The entire form structure should be stored in a JavaScript array/object, for example:

```js
{
  id: unique_id,
  type: "text" | "email" | "select" | "checkbox" | "radio",
  label: "Full Name",
  placeholder: "Enter your name",
  required: true,
  options: ["Option 1", "Option 2"] // only for select/radio/checkbox
}
```

Also:

* Display this JSON structure in a **debug panel** for testing.

---

### **5. UI / UX Expectations**

* Use **HTML + CSS + Vanilla JavaScript only** (no frameworks).
* UI should be **clean and simple**.
* Modal should appear as an overlay with a **dark background**.
* Styling can be custom or Bootstrap.
* Support:

  * **Drag & drop** for reordering fields
  * **Save form** to `localStorage`
  * **Load form** from `localStorage`

---

