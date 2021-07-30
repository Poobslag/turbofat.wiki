Refactoring week occurs the week after a major milestone release. Milestone releases introduce a lot of major features and it's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

- `old-save.gd` alternates between `save_item["value"]` and `save_item.value`. It should be consistent
- Extract constants classes for scripts where import order matters, such as creature constants, overworld constants, and creature orientation. These should be separated into classes which have nothing but constants, which can be imported first.
- Remove unused 'next_chat_tree' field. This was used before 'preroll' and 'postroll' cutscenes were a thing.
- Replace chat_path with chat_key. Instead of creatures/chattables referencing full chat_paths like 'res://assets/main/chat/meet-the-competition.chat' we should be able to reference chat_keys like 'chat/meet-the-competition'
- Move/rename ChatHistory.path_from_history_key. It's not history specific, it should be something like 'path_from_chat_key' and should be somewhere else.