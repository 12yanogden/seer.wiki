The process of building the command uses the builder and composition pattern, each to help the code scale beyond its original design.

### The Builder Pattern
The builder pattern implemented in seer is a natural extension of the builder pattern inherited from the builder pattern used in clap's Command. Without the composition pattern, the CommandBuilder would be the only entity required for building the command since clap already implements the rest. In fact, that's how the command was originally written, until the need for more testability.

### The Composition Pattern
The reason for the composition pattern is allow for better testability in strategy factories and strategies. If the CommandBuilder is composed of many smaller builders, then each of those smaller builders can be used in tests, without having to worry about including all Args and ArgGroups. In addition, the CommandBuilder file was becoming unreasonably large because of the number of Args and ArgGroups and their respective tests. Now the code is split up into smaller and more manageable files, it is easier to maintain and scale.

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
flowchart TB
    CommandBuilder --> StrategyFactoryA
    CommandBuilder --> StrategyFactoryB

    StrategyFactoryA --> StrategyA1
    StrategyFactoryA --> StrategyA2
    StrategyFactoryA --> StrategyA3

    StrategyFactoryB --> StrategyB1
    StrategyFactoryB --> StrategyB2
    StrategyFactoryB --> StrategyB3
```

#### Layers
##### The Command Builder
Calls each of the Strategy Factories. Returns a fully assembled command for execution.
##### The Strategy Factories
Call each of the Strategies for their respective Args and ArgGroups. Adds an ArgGroup to regulate how strategies interact.
##### The Strategies
Adds at least one Arg, but can add multiple Args and an ArgGroup.