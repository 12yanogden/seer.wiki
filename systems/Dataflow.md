This article aims to describe how data is passed through the seer command.

## The DTO Pattern
The Data Transfer Object (DTO) pattern is used in tandem with the Chain of Responsibility Pattern to maintain context from one handler to another. Think of it as a product being progressively assembled as it travels down a conveyer belt.

## The Chain of Responsibility Pattern
There are a set number of phases that the data must pass through to ultimately produce the end result that's printed for the user.

```mermaid
%%{ init:
	{
		'theme': 'base',
		'themeVariables': {
			'primaryColor': '#F5F5F5',
			'primaryTextColor': '#1E1E1E',
			'primaryBorderColor': '#757575',
			'lineColor': '#757575'
		}
	}
}%%
flowchart LR
validate --> source --> search --> edit --> print
search --> evaluate --> print
```
#### Validate
The validate phase applies validations to user input that are not supported by clap. If the validations fail, an error will be returned. Else, the data will be passed to the next phase.

#### Source
The source phase fetches the text that will be searched through, be it from file, passed in as a string, or any other method. This phase ultimately produces a list of Sources that will be stored in the DTO. Any search hits will be mapped to these sources so the printed output can indicate each search hit's origin.

### Edit
The edit phase will apply edits to the search hits. An edit could be prepending a string, appending a string, or replacing the search hit with a new string.

### Evaluate
The evaluate phase will add an Evaluation to the DTO, containing meta data about the search hits that can be displayed to the user. A typical example would be the number of search hits found.

### Print
The print phase receives the DTO and prints feedback to the user.
```mermaid
flowchart LR
```