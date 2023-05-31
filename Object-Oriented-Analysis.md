# Documents

## Certificate

| Responsibilities | Collaborators |
| --- | --- |
| Generate certificate image | App |

## Letter

| Responsibilities | Collaborators |
| --- | --- |
| Generate letter DOCX document | App |
| Convert word document to PDF |     |

## Email

| Responsibilities | Collaborators |
| --- | --- |
| Generate email template to recipient | App |
| Attach generated documents to email | Certificate |
|     | Letter |

# Application

## App

| Responsibilities | Collaborators |
| --- | --- |
| Create GUI for application | Email |
| Take input from user | Certificate |
| Initialize document generation | Letter |
|     | ConfirmationWindow |
|     | ToplevelWindow |

## ConfirmationWindow

| Responsibilities | Collaborators |
| --- | --- |
| Prompt user to confirm their action | App |

## ToplevelWindow

| Responsibilities | Collaborators |
| --- | --- |
| Display message contingent on action | App |

## Tabview

| Responsibilities | Collaborators |
| --- | --- |
| Hold tab contents for different use cases | App |
|     | ConfirmationWindow |
|     | ToplevelWindow |