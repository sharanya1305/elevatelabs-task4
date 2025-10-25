🔒 Firewall Setup and Rule Testing on Windows
📌 Objective

The purpose of this exercise is to configure and test basic firewall rules in a Windows environment. By the end of this process, you will understand how to allow or block specific network traffic using Windows Firewall and verify that the rules are applied correctly. This is an essential skill for securing a system and controlling network access.

🛠️ Tools Used

Windows Firewall with Advanced Security – for creating, managing, and monitoring firewall rules.

Telnet Client – to test if the firewall rules are functioning as intended by attempting to connect to blocked ports.

⚙️ Detailed Steps Performed
1️⃣ Reviewing Existing Firewall Rules

Before making any changes, it is important to know the current firewall configuration:

Open Windows Firewall with Advanced Security by typing wf.msc in the Run dialog (Win + R).

Navigate to Inbound Rules.

Review all existing rules to understand which services or ports are currently allowed or blocked.

This ensures we do not accidentally block important services or duplicate existing rules.

2️⃣ Adding a Firewall Rule to Block Telnet
🔹 Block Inbound Traffic on Telnet Port (23)

Go to Inbound Rules → New Rule → Port.

Select TCP and specify port 23.

Choose Block the connection and apply the rule to all profiles (Domain, Private, Public).

This ensures that Telnet connections are blocked, which is a common security practice since Telnet is insecure.

3️⃣ Testing the Firewall Rule
✅ Test Block Rule (Telnet – Port 23)

Run the following command in Command Prompt to test Telnet access:

telnet localhost 23


Expected Result: Connection should fail, indicating the firewall rule is successfully blocking traffic.

📝 Observations & Conclusion

Blocking Telnet improves system security by preventing unencrypted remote access.

Firewall rules are an effective way to control which services are accessible on a system.

Regularly reviewing and updating firewall rules is essential for maintaining a secure Windows environment.
