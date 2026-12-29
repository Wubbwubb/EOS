**Home Assistant: on and off no longer replace a number setting.** An entity in
`adapter.homeassistant.config_entity_ids` whose state is e.g. `on`, `off`, `open` or `idle` no
longer sets a setting that is a number to 1 or 0. The setting keeps its value and the log names the
setting and the entity. Settings that are on or off still accept these states. Use an entity with
a numeric state to set a number ([#1985](https://github.com/Akkudoktor-EOS/EOS/issues/1985)).
