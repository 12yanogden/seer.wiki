## The Factory and the Strategy Pattern
The Factory and the Strategy patterns work together to apply each phase of the responsibility chain in a customizable way.

With each argument given by the user, there is a strategy behind it. For example, the `--file [filepath]` argument indicates that the user wants to utilize the FileStrategy in the source phase of the responsibility chain to get the text to search within.

Since there are so many combinations of arguments, each with their respective strategies, the StrategyFactories have the responsibility of determining which Strategies to use, given the user's input.

Consider the Search phase of the responsibility chain. Each execution of the seer command requires two strategies within the Search phase: a search strategy and a frequency strategy. The search strategy will collect a list of hits and the frequency strategy will filter those hits by the frequency chosen by the user (e.g. every 2nd hit).

Deciding which search strategy and which frequency strategy to use is the responsibility of the StrategyFactories. Using the SearchStrategyFactory and the FrequencyStrategyFactory, the search phase of the responsibility chain can simply call make() on each to return their respective strategies, according to user inputs.

```
for strategy in strategies:
	if strategy::isIntended(dto):
		return new strategy
```


