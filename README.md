A Roam Research component to cycle through a list of different tags or pages with just a click. Great for attributes or projects whose status changes.

## Quick Example
<img src="https://github.com/8bitgentleman/roam-depot-tag-cycle/raw/main/example4.gif" width="200"></img>

## Setup 
First make sure that __User code__ is enabled in your settings. This allows custom components in your graph.

<img src="https://github.com/8bitgentleman/roam-depot-tidy-todos/raw/main/settings.png" width="300"></img>

## Usage

### Step 1: Insert the Component
The easiest way to insert the component is through Roam's native template menu. Simply type `;;` and look for **tag-cycle**.

<img src="https://github.com/8bitgentleman/roam-depot-tag-cycle/raw/main/template.png" max-width="400"></img>

### Step 2: Create Your Tag List
Create a **parent block** with child blocks for each tag you want to cycle through. This can be saved anywhere in your graph.

**Important:** Each tag must be a child block (indented beneath the parent), not a separate page.

Example structure:
```
My Statuses
  Not Started
  In Progress
  Done
```

To create this in Roam:
1. Type the parent name (e.g., "My Statuses")
2. Press Enter to create a new line
3. Press Tab to indent and create a child block
4. Type your first tag (e.g., "Not Started")
5. Press Enter and Tab again, type the next tag
6. Repeat for each tag

Do NOT create these as separate pages or click on page links—they must be child blocks.

### Step 3: Reference the List in the Component
Within the tag-cycle component, reference your parent block by its UID:

1. Find the parent block's menu (click the three dots next to "My Statuses")
2. Copy the block reference
3. In the component attribute, enter the reference to your list

See the explainer for clarification:

<img src="https://github.com/8bitgentleman/roam-depot-tag-cycle/raw/main/explainer.png" max-width="300"></img>

<img src="https://github.com/8bitgentleman/roam-depot-tag-cycle/raw/main/example3.gif" max-width="300"></img>

## More Examples

<img src="https://github.com/8bitgentleman/roam-depot-tag-cycle/raw/main/example2.gif" width="200"></img>