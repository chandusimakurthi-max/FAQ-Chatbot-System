# FAQ-Chatbot-System
It is faq based ai chatbot system answer the user questions with expected answer 
name: FAQ Chatbot
on:
  issues:
    types: [opened]

jobs:
  reply-faq:
    runs-on: ubuntu-latest
    permissions:
      issues: write
    steps:
      - name: Check for Keywords and Reply
        uses: actions/github-script@v7
        with:
          script: |
            const issueBody = context.payload.issue.body.toLowerCase();
            const issueTitle = context.payload.issue.title.toLowerCase();
            const content = issueTitle + " " + issueBody;

            // Define your FAQ map (Keyword: Response)
            const faqs = {
              "install": "🛠️ **Installation Help**: Please check our [Installation Guide](https://github.com/USER/REPO#install).",
              "contribute": "🤝 **Contribution**: We love PRs! See our [CONTRIBUTING.md](./CONTRIBUTING.md).",
              "license": "⚖️ **License**: This project is under the MIT License.",
              "error 404": "🔍 **404 Error**: This usually means the path is wrong. Check your config file."
            };

            let response = "";
            for (const [keyword, message] of Object.entries(faqs)) {
              if (content.includes(keyword)) {
                response += message + "\n\n";
              }
            }

            if (response !== "") {
              github.rest.issues.createComment({
                issue_number: context.issue.number,
                owner: context.repo.owner,
                repo: context.repo.repo,
                body: "👋 Hi there! I'm the FAQ bot. Based on your issue, here is some info that might help:\n\n" + response
              });
          
