# Week 4: XML vs JSON comparison

Team members: mintravadee , phattarawadee , ______________________

Open `patients.xml` (Week 3 format) and `patients.json` (this week) side by side. Both files describe the same two fictional patients. Replace each `___` with your answer, then commit with the message `Complete XML vs JSON comparison`.

## 1. Identifiers and status

How does each format store a patient's `id` and `status`?

- XML: stores id and status as attributes inside the patient element.
- JSON: stores id and status as key-value pairs inside the patient object.

## 2. Lists

How does each format store Amina Noor's list of allergies?

- XML: uses an allergies element containing multiple allergy elements
- JSON: uses an array of strings containing "penicillin" and "latex"

## 3. Size

Copy the numbers from the **XML vs JSON size** panel on your live site.

- patients.xml: _912__ characters
- patients.json: _938__ characters
- patients.json minified: _585__ characters

Why is the indented JSON file larger than the minified version, and which one would a web API usually send?

___

## 4. Special characters

In Week 3 you had to write `&amp;` for the ampersand in "Sepsis & dehydration". What does JSON need for the same text? Which characters must be escaped inside a JSON string?

- JSON does not require `&amp;` for an ampersand. We can write "Sepsis &        dehydration" directly in a JSON string.

___

## 5. Each student explains one nested value

Write the full path from the top of `patients.json` to one nested value, and the value it returns. Example: `clinic.patients[0].contact.phone` returns `"555-0142"`. Each student picks a different value.

| Student | Path | Value |
| 1 | clinic.patients[0].contact.phone | 555-0142 |
| 1 | clinic.patients[0].contact.preferredLanguag | Thai |
| 2 | clinic.patients[1].contact.phone | 555-0143 |
| 2 | clinic.patients[1].contact.preferredLanguage | German |

## 6. Which format would you choose?

In one or two sentences: when would your team pick JSON, and when would you still pick XML?

- Our team choose JSON for web applications because it is lightweight, easy to read, and works well with JavaScript. However, we choose XML for document based data and systems that require XML.
___
