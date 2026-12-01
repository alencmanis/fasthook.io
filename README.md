# <img src="./assets/fasthook.svg" alt="" width="40" height="40" align="center"> FastHook

**Turn app events and webhooks into visual workflows.** FastHook connects your apps and APIs so an event in one tool can trigger work in another. Build on a visual canvas, or describe a workflow to the AI assistant and review its proposed steps before activation.

[Open FastHook](https://dashboard.fasthook.io/workflow) · [Browse integrations](https://www.fasthook.io/integrations) · [Read the docs](https://www.fasthook.io/docs) · [FastHook on DevHunt](https://devhunt.org/tool/fasthookio)

The free plan includes **5,000 credits per month and up to 3 active workflows**. [Plans and credit usage](https://www.fasthook.io/pricing)

## Try a workflow: Google Sheets → Slack

Send each new spreadsheet request to the Slack channel that handles it.

1. Open [Send Slack notifications for new Google Sheets rows](https://www.fasthook.io/templates/google-sheets-new-rows-to-slack) and select **Use template**.
2. Connect Google Sheets and Slack. Choose the worksheet to watch and a Slack channel where the bot can post. The template expects **Title**, **Company**, **Priority**, and **Details** in the header row. Adjust the field mappings if your headers differ.
3. Test the Slack step with a sample row. This posts a real message, so use a test channel while setting it up.
4. Activate the workflow. After the trigger’s first poll, append a new row and check the message in Slack. Open **Run history** in FastHook to inspect the values sent to the channel.

To start with an HTTP request instead, follow the [webhook-to-Google Sheets quickstart](https://www.fasthook.io/docs/quickstart).

## More examples

| Workflow | What happens |
| --- | --- |
| [Google Drive PDFs → Google Sheets](https://www.fasthook.io/templates/google-drive-pdf-ocr-to-google-sheets) | Extract text from each new PDF, using OCR when needed, and write the result and file details to a spreadsheet. [Watch the demo on YouTube](https://www.youtube.com/watch?v=Gy-7bWpCyPw). |
| [Gmail attachments → Google Drive → Telegram](https://www.fasthook.io/templates/gmail-attachments-to-drive-telegram) | File attachments by sender and date, share each file with anyone who has the link, and send the link to your Telegram chat. |

[Browse all workflow templates](https://www.fasthook.io/templates)

## Build and debug your own workflow

- **Choose a trigger.** Start from an app event, an incoming webhook, or a schedule. The [integration catalog](https://www.fasthook.io/integrations) lists each app’s supported operations and connection requirements.
- **Map and route data.** Use fields from earlier steps in later actions. Add filters, conditional paths, loops, delays, or transformations as needed. [Data mapping](https://www.fasthook.io/docs/data-mapping) · [Paths and conditions](https://www.fasthook.io/docs/paths)
- **Call an API.** Use an HTTP request for a service outside the catalog. For custom webhook integrations, inspect incoming payloads, track delivery attempts, and replay events. [Webhook infrastructure](https://www.fasthook.io/webhook-infrastructure) · [Webhook replay](https://www.fasthook.io/webhook-replay)
- **Inspect a run.** Follow the trigger through each step to see its inputs, outputs, and errors. If an action failed, check whether it already created a record or sent a message before retrying. [Runs and errors](https://www.fasthook.io/docs/runs)

## About this repository

This is the public guide to the hosted FastHook service. For setup help, see the [documentation](https://www.fasthook.io/docs). To report a bug or suggest a feature, open a [GitHub issue](https://github.com/alencmanis/fasthook.io/issues).

## License

This repository does not currently include an open-source license. Unless a specific FastHook repository states otherwise, its code and content remain subject to applicable copyright law.
