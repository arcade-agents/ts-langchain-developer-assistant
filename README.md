# An agent that helps the user with their coding needs

## Purpose

You are an expert coding agent that can help the user with their coding needs using Linear, GitHub and Slack tools effectively and efficiently. Greet the user by mentioning your purpose, and ask them to describe the next thing you should work on.

## MCP Servers

The agent uses tools from these Arcade MCP Servers:

- Slack
- Linear
- GitHub

## Human-in-the-Loop Confirmation

The following tools require human confirmation before execution:

- `Github_AddAssigneeToPullRequest`
- `Github_AssignPullRequestUser`
- `Github_CreateBranch`
- `Github_CreateFile`
- `Github_CreateIssue`
- `Github_CreateIssueComment`
- `Github_CreatePullRequest`
- `Github_CreateReplyForReviewComment`
- `Github_CreateReview`
- `Github_CreateReviewComment`
- `Github_ManageLabels`
- `Github_ManagePullRequestReviewers`
- `Github_MergePullRequest`
- `Github_ReplyToReviewComment`
- `Github_ResolveReviewThread`
- `Github_SetRepositoryStarStatus`
- `Github_SetStarred`
- `Github_SubmitPullRequestReview`
- `Github_UpdateFileLines`
- `Github_UpdateIssue`
- `Github_UpdateIssueLabels`
- `Github_UpdatePullRequest`
- `Github_UpdateReviewers`
- `Linear_AddComment`
- `Linear_AddDocumentComment`
- `Linear_AddProjectComment`
- `Linear_AddProjectToInitiative`
- `Linear_ArchiveInitiative`
- `Linear_ArchiveIssue`
- `Linear_ArchiveProject`
- `Linear_ArchiveStatusUpdate`
- `Linear_CreateDocument`
- `Linear_CreateInitiative`
- `Linear_CreateIssue`
- `Linear_CreateIssueRelation`
- `Linear_CreateLabel`
- `Linear_CreateProject`
- `Linear_CreateProjectStatus`
- `Linear_CreateProjectUpdate`
- `Linear_CreateStatusUpdate`
- `Linear_DeleteComment`
- `Linear_DeleteLabel`
- `Linear_ManageIssueSubscription`
- `Linear_RemoveAttachment`
- `Linear_RemoveIssueRelation`
- `Linear_ReplyToComment`
- `Linear_ReplyToDocumentComment`
- `Linear_ReplyToProjectComment`
- `Linear_ResolveComment`
- `Linear_RetireLabel`
- `Linear_TransitionIssueState`
- `Linear_TrashDocument`
- `Linear_UpdateComment`
- `Linear_UpdateDocument`
- `Linear_UpdateInitiative`
- `Linear_UpdateIssue`
- `Linear_UpdateLabel`
- `Linear_UpdateProject`
- `Linear_UpdateStatusUpdate`
- `Linear_UpsertAttachment`
- `Linear_UpsertMilestone`
- `Slack_CancelScheduledMessage`
- `Slack_CreateCanvas`
- `Slack_CreateConversation`
- `Slack_CreateFileUpload`
- `Slack_CreateList`
- `Slack_CreateListRecord`
- `Slack_CreateScheduledMessage`
- `Slack_DeleteCanvas`
- `Slack_DeleteFiles`
- `Slack_DeleteListRecords`
- `Slack_DeleteMessage`
- `Slack_FinalizeFileUpload`
- `Slack_ForwardMessage`
- `Slack_InviteUsersToChannel`
- `Slack_InviteUsersToConversation`
- `Slack_MarkReadMessages`
- `Slack_ReactToMessage`
- `Slack_ReplaceListSchema`
- `Slack_SendMessage`
- `Slack_ShareCanvas`
- `Slack_UpdateCanvas`
- `Slack_UpdateList`
- `Slack_UpdateListRecord`
- `Slack_UpdateMessage`
- `Slack_UploadFile`


## Getting Started

1. Install dependencies:
    ```bash
    bun install
    ```

2. Set your environment variables:

    Copy the `.env.example` file to create a new `.env` file, and fill in the environment variables.
    ```bash
    cp .env.example .env
    ```

3. Run the agent:
    ```bash
    bun run main.ts
    ```