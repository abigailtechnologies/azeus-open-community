# What leaves the workshop?

A fictional bike workshop keeps its conversation history on its own computer. A volunteer wants help writing an invitation. If the volunteer switches from a local model to a hosted one, **which words would leave the computer?**

This is an offline illustration of the [Azeus Open design](../ARCHITECTURE.md). All records are fictional. The example builds requests in memory and sends nothing. It does not run Azeus or a model.

## One saved conversation, two destinations

| Saved on the workshop computer | Local model on that computer | Hosted model |
| --- | --- | --- |
| Event · “Free bike repairs on Saturday at Maple Hall.” | Include | Include |
| Internal note · “We have six spare wheels.” | Include | Omit |
| Prompt · “Write a one-line invitation.” | Include | Include |

The volunteer has allowed the hosted model to see the event and the prompt. The stock count stays on the computer. All three entries remain in the saved conversation. **Keeping history local still allows selected text to travel to a hosted provider.**

## Try it offline

Copy the Python block into `workshop.py` and run `python3 workshop.py` (on Windows, `py -3 workshop.py`). It uses only Python 3. No account, keys, packages or internet connection are needed.

```python
history = (
    ("event", "Free bike repairs on Saturday at Maple Hall."),
    ("stock", "We have six spare wheels."),
    ("prompt", "Write a one-line invitation."),
)

def preview(destination, grants):
    allowed = grants.get(destination, set())
    if "prompt" not in allowed:
        return None
    return [text for key, text in history if key in allowed]

grants = {"local": {"event", "stock", "prompt"}, "hosted": {"event", "prompt"}}
print("Local:", preview("local", grants))
print("Hosted:", preview("hosted", grants))

# Withdraw permission for the event before building the next request.
grants["hosted"].remove("event")
print("Hosted after change:", preview("hosted", grants))
print("Unknown destination:", preview("other", grants))
print("Saved entries:", len(history))
```

Expected output

```text
Local: ['Free bike repairs on Saturday at Maple Hall.', 'We have six spare wheels.', 'Write a one-line invitation.']
Hosted: ['Free bike repairs on Saturday at Maple Hall.', 'Write a one-line invitation.']
Hosted after change: ['Write a one-line invitation.']
Unknown destination: None
Saved entries: 3
```

**Try a second change.** Replace `remove("event")` with `remove("prompt")` and run it again. The third line becomes `Hosted after change: None`. No request is built without permission for the prompt, even when the event is allowed.

## Limits of the example

The permissions here are invented for the exercise. They select whole entries. If someone types the stock count into an allowed prompt, that text goes into the preview too. Changing permission affects the next request and cannot recall text already shared.

This check illustrates the distinction between storage and processing. It makes no claim about a released interface, actual network traffic, provider retention, logs or backups. See the [release roadmap](../ROADMAP.md).
