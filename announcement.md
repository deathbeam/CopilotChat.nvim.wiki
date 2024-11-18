## Improved autocompletion

nvim-cmp autocompletion integration was removed in favour of custom simple autocomplete with tailored output specific to the plugin. This autocompletion works for everyone instead of relying on anything specific and can be disabled via `chat_autocomplete` property.

Completion results are also improved and they now contain also context, model and agent descriptions and with new context there is also manual trigger for inputs (e.g #context:<tab>).

![image](https://github.com/user-attachments/assets/fe00ff13-43b1-4994-9414-8a2a6c3a0b71)

![image](https://github.com/user-attachments/assets/06658255-8b72-4186-b968-1439a51c8ad6)

![image](https://github.com/user-attachments/assets/7dba9ba7-c8c5-4426-957c-5ce355131d49)

## Improved performance

Embedding processing was reworked and embeddings are now cached when used based on quick hash algorithm. This means that talking about same buffer/file or multiple files should be *a lot* faster.

## Improved diffs

Diffs now support code excerpts on top of replacing whole selection when using /COPILOT_GENERATE.

![image](https://github.com/user-attachments/assets/875e176d-4eca-4e4c-96d4-5e41a8f1bfcf)

## Copilot Extension Agents

Agents are used to determine the AI agent used for the chat. You can list available agents with `:CopilotChatAgents` command.  
You can set the agent in the prompt by using `@` followed by the agent name.  
Default "noop" agent is `copilot`.

For more information about extension agents, see [here](https://docs.github.com/en/copilot/using-github-copilot/using-extensions-to-integrate-external-tools-with-copilot-chat)  
You can install more agents from [here](https://github.com/marketplace?type=apps&copilot_app=true)

![image](https://github.com/user-attachments/assets/c089fd3e-7967-4d27-80ab-575a38bc61e8)

## Sticky Prompts

You can set sticky prompt in chat by prefixing the text with `> ` using markdown blockquote syntax.  
The sticky prompt will be copied at start of every new prompt in chat window. You can freely edit the sticky prompt, only rule is `> ` prefix at beginning of line.  
This is useful for preserving stuff like context and agent selection (see below).  
Example usage:

```markdown
> #files

List all files in the workspace
```

```markdown
> @models Using Mistral-small

What is 1 + 11
```

![image](https://github.com/user-attachments/assets/dee5adc5-e974-4014-836f-664a92ffc7b8)

## Reworked Contexts

Contexts are used to determine the context of the chat.  
You can add context to the prompt by using `#` followed by the context name (multiple contexts are supported).  
If context supports input, you can set the input in the prompt by using `:` followed by the input (or pressing `complete` key after `:`).  
Default contexts are:

- `buffer` - Includes specified buffer in chat context (default current). Supports input.
- `buffers` - Includes all buffers in chat context (default listed). Supports input.
- `file` - Includes content of provided file in chat context. Supports input.
- `files` - Includes all non-hidden filenames in the current workspace in chat context. Supports input.
- `git` - Includes current git diff in chat context (default unstaged). Supports input.

You can define custom contexts very easily:

```lua
{
  contexts = {
    birthday = {
      input = function(callback)
        vim.ui.select({ 'user', 'napoleon' }, {
          prompt = 'Select birthday> ',
        }, callback)
      end,
      resolve = function(input)
        input = input or 'user'
        local birthday = input
        if input == 'user' then
          birthday = birthday .. ' birthday is April 1, 1990'
        elseif input == 'napoleon' then
          birthday = birthday .. ' birthday is August 15, 1769'
        end

        return {
          {
            content = birthday,
            filename = input .. '_birthday',
            filetype = 'text',
          }
        }
      end
    }
  }
}
```

![image](https://github.com/user-attachments/assets/90801bc1-e9f3-482d-b7c6-e42f3d751730)

![image](https://github.com/user-attachments/assets/208c8180-dee6-411b-842e-36973b2d5ac1)
