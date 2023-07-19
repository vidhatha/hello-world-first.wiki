
We are excited to announce the launch of our **Antigranular Bug Bounty Program**! We value the contributions of the security community at large and are inviting security researchers and privacy enthusiasts to help us ensure the safety and security of our platform.

Our Bug Bounty Program encourages the discovery and responsible disclosure of potential vulnerabilities on our website. We are offering rewards for qualifying bug reports, with the reward level based on the severity of the discovered vulnerability. The full rules, scope, and details of our Bug Bounty Program are available below.

We have also set up a dedicated Discord channel for the program, where you can ask questions, discuss non-sensitive findings, and connect with our security team and other researchers. To join the channel, [click here](https://discord.com/channels/904342660339359744/904342660339359747).

By hosting this Bug Bounty Program, we hope to foster a collaborative relationship with our users and the wider security community. Your insights and expertise can help us create a safer and more secure experience for everyone.

We are looking forward to your participation. Happy hunting!

## Scope
Our bug bounty program covers the following components:

1. **Website**: All web pages under the main domain ([www.antigranular.com](https://www.antigranular.com/)) and subdomains. This includes, but is not limited to:
* Bugs in the user registration and authentication process
* Flaws that could affect the confidentiality, integrity, or availability of user data
* Security misconfigurations
* Injection vulnerabilities

2. **Datasets**: All datasets provided for competitions are within the scope. This includes, but is not limited to:
* Errors or inconsistencies in the datasets
* Privacy concerns, such as unintended inclusion of sensitive data
* Problems with dataset download or access functionality

3. **Notebooks**: The execution environment for notebooks, the sample notebooks provided, and the notebook submission and evaluation system. This includes, but is not limited to:
* Bugs that allow code in notebooks to escape their isolated execution environment or access data they shouldn't
* Errors in the evaluation or scoring of notebook results
* Issues with notebook upload or download functionality

3. **Competition Wording/Documentation**: All descriptions, rules, and accompanying documentation for competitions. This includes, but is not limited to:
* Ambiguities, inconsistencies, or errors in competition rules or descriptions
* Bugs in the display or formatting of competition documentation

## Rules
By participating in our Bug Bounty Program, you agree to adhere to these rules:

1. **Respect Privacy**: Never attempt to access, view, download, or modify data that does not belong to you. Always respect the privacy and personal data of our users.

2. **No Disruption**: Do not perform any actions that may disrupt our services or negatively impact other users. This includes, but is not limited to, Denial of Service attacks, spamming, or causing unnecessary load on our servers.

3. **Legal Compliance**: Always abide by all applicable laws and regulations. 

4. **No Social Engineering**: Do not attempt to trick, deceive, or manipulate our staff or users in order to exploit a vulnerability.

5. **Responsible Disclosure**: If you discover a vulnerability, please share it with us confidentially before disclosing it publicly. Give us a reasonable amount of time to fix the issue before making it public.

6. **Detailed Reports**: Provide a detailed report with reproducible steps when reporting a vulnerability. The better the report, the easier it will be for us to understand and fix the issue. Reports that do not include a detailed explanation or a clear proof of concept may not be eligible for a reward.

7. **Scope Compliance**: Only target your research on the components specified in the program scope. Actions outside of the scope will be considered non-compliant.

8. **No Duplicate Reports**: Only the first report of a specific vulnerability will be rewarded. Check our list of known issues (if available) before submitting a report.

9. **Reward Eligibility**: To be eligible for a reward, you must be the first person to report the vulnerability, the vulnerability must be in-scope, your actions must be in compliance with the rules, and you must provide a valid proof of concept.

By submitting a bug, you acknowledge that you have read and agreed to these rules.

## Submission Process

1. **Prepare Your Report**: Your bug report should include a description of the bug, detailed steps to reproduce the issue, an assessment of the potential impact, and any evidence such as screenshots or logs. If you have suggestions on how to fix or mitigate the bug, feel free to include them as well.

2. **Submit the Bug**: Send your bug report to us via bugbounty@antigranular.com. Make sure to include all the relevant information from your report.

## Triage Process

We appreciate your efforts to help improve our platform. Once you submit a bug, here's what you can expect:

1. **Acknowledgement**: After you submit a bug, you'll receive an acknowledgement that we've received your submission. We aim to send this acknowledgement within 48 hours of submission.

2. **Validation**: Our security team will review your submission and try to reproduce the bug based on the information provided. This helps us confirm whether the bug is valid and assess its severity.

3. **Classification**: If the bug is valid, we classify it based on its impact and severity.

4. **Response**: We'll get back to you with our assessment of the bug. If the bug is valid, this response will include its classification and the reward level, if applicable. If the bug is not valid, we'll explain why. Please allow up to 2 weeks for this step, although we strive to respond sooner if possible.

5. **Remediation and Reward**: We then work on fixing the bug. Once the bug is fixed, we'll send your reward, if applicable. Note that the timing of this step can vary depending on the complexity of the bug.

6. **Communication**: Throughout this process, we'll keep you updated on the status of your submission. You can also reach out to us anytime if you have questions or need updates.

Please note that while we strive to adhere to these timelines, some bugs may require more time to handle, especially if they are complex or require coordination with other teams or entities. We appreciate your patience and understanding throughout this process.

## Reward Levels

Rewards for our Bug Bounty Program are based on the severity of the vulnerability reported. The severity is determined according to the potential impact of the vulnerability and the complexity of exploiting it.

1. **Critical Impact (e.g., Privilege Escalation, Unauthorized Access to User Data, Manipulating Competition Results)**: For vulnerabilities that could significantly harm the integrity, availability, or confidentiality of user data or our system, or could enable unauthorized manipulation of competition results. The reward will be of significant value, reflecting the severity of these types of bugs.

2. **High Impact (e.g., Cross-Site Scripting, CSRF, Access to Other Users' Private Notebooks)**: For vulnerabilities that could potentially impact many users, allow viewing or modifying other users' private notebooks, or allow unauthorized changes to user data. The reward for these types of vulnerabilities will be moderately high, reflecting their serious nature.

3. **Medium Impact (e.g., Information Disclosure, Server Misconfigurations, Bugs in Dataset Upload/Download)**: For vulnerabilities that could lead to the disclosure of non-sensitive information, or could negatively affect the user experience or our service, but are less likely to impact critical data. This includes issues with dataset upload/download functionality. The reward will be moderate for these types of bugs.

4. **Low Impact (e.g., Display Bugs, UI/UX Issues, Minor Errors in Datasets or Documentation)**: For minor issues that have a limited impact on user experience and no significant security impact. The reward will be comparatively smaller for these types of bugs.

The actual reward for each level will be determined by various factors, including the quality of the report, the level of detail provided, the complexity of exploiting the vulnerability, and the potential risk if the vulnerability were to be exploited. We'll establish specific reward amounts as we finalize the program details.

Rewards are granted entirely at our discretion. The existence of a reward does not guarantee payment, which is determined after the reported vulnerability has been successfully validated and reproduced by our security team.
