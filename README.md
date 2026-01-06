
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Battlecraft-Studios | Support Tickets</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Tahoma, sans-serif;
}

body {
    background: linear-gradient(135deg, #0f0f1a, #1a1a2e);
    color: #ffffff;
    line-height: 1.6;
}

header {
    background: rgba(0, 0, 0, 0.6);
    padding: 70px 20px;
    text-align: center;
    border-bottom: 2px solid #5da9ff;
}

header h1 {
    font-size: 3rem;
    letter-spacing: 2px;
}

header p {
    font-size: 1.2rem;
    color: #bcdcff;
}

section {
    max-width: 1000px;
    margin: auto;
    padding: 60px 20px;
}

.card {
    background: rgba(255, 255, 255, 0.05);
    padding: 30px;
    margin-bottom: 35px;
    border-radius: 15px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
}

h2 {
    color: #5da9ff;
    margin-bottom: 15px;
    font-size: 2rem;
}

form {
    display: flex;
    flex-direction: column;
    gap: 15px;
}

input, textarea {
    padding: 12px;
    border-radius: 8px;
    border: none;
    background: #1c1c2e;
    color: white;
    font-size: 1rem;
}

textarea {
    min-height: 120px;
    resize: vertical;
}

button {
    background: #5da9ff;
    color: black;
    font-weight: bold;
    padding: 12px;
    border-radius: 10px;
    cursor: pointer;
    border: none;
    transition: 0.3s;
}

button:hover {
    background: #89c2ff;
}

footer {
    background: #0a0a14;
    text-align: center;
    padding: 25px;
    font-size: 0.9rem;
    color: #aaa;
}

footer span {
    color: #5da9ff;
}
</style>
</head>

<body>

<header>
    <h1>Battlecraft-Studios</h1>
    <p>Support Ticket System</p>
</header>

<section>

<div class="card">
    <h2>ℹ️ General Support</h2>
    <p>General enquiries or low-priority issues.</p>

    <form onsubmit="sendTicket(event, GENERAL)">
        <input placeholder="Discord Username" required>
        <input placeholder="Discord ID" required>
        <textarea placeholder="Issue" required></textarea>
        <button>Submit Ticket</button>
    </form>
</div>

<div class="card">
    <h2>⚠️ Article 2 Support</h2>
    <p>Not a major incident, but needs to be handled as soon as possible.</p>

    <form onsubmit="sendTicket(event, ARTICLE2)">
        <input placeholder="Discord Username" required>
        <input placeholder="Discord ID" required>
        <textarea placeholder="Issue" required></textarea>
        <textarea placeholder="Evidence (links, screenshots, details)" required></textarea>
        <button>Submit Ticket</button>
    </form>
</div>

<div class="card">
    <h2>🚨 Article 3 Support</h2>
    <p><strong>Major incident</strong> — requires immediate attention.</p>

    <form onsubmit="sendTicket(event, ARTICLE3)">
        <input placeholder="Discord Username" required>
        <input placeholder="Discord ID" required>
        <textarea placeholder="Issue" required></textarea>
        <input placeholder="Members Involved" required>
        <input placeholder="Time & Date" required>
        <textarea placeholder="Evidence (links, screenshots, details)" required></textarea>
        <button>Submit Ticket</button>
    </form>
</div>

</section>

<footer>
© 2026 <span>Battlecraft-Studios</span> • All Rights Reserved
</footer>

<script>
const GENERAL = "https://discord.com/api/webhooks/1457992754226532486/OcSBcIVoGOHpRRpQoY3dSbrDRQRZt-LwfZGvmQBmNfTr40hWdRv0XsjdYL1YkCBclOzH";
const ARTICLE2 = "https://discord.com/api/webhooks/1457992814091702342/mkcKeoYt6aMEMbzhQbk1hj8DPLzUrcU7KF4uTxaA3UzVixhJxywxRB0kjPC_98iL9Lo9";
const ARTICLE3 = "https://discord.com/api/webhooks/1457992865304150036/tKGYcGhqxp7BU7HWexjz-FuFvCMd2NQJS5C6-Xqr7Bh07NFhgXGeEJZtCsbfw_buwgMh";

function generateTicketID() {
    return Math.floor(100000 + Math.random() * 900000);
}

function sendTicket(event, webhook) {
    event.preventDefault();

    const ticketID = generateTicketID();
    const fields = event.target.querySelectorAll("input, textarea");

    let message = `🎟️ **New Support Ticket**\n`;
    message += `**Ticket ID:** #${ticketID}\n\n`;

    fields.forEach(field => {
        message += `**${field.placeholder}:** ${field.value}\n`;
    });

    fetch(webhook, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ content: message })
    })
    .then(() => {
        alert(`Ticket submitted successfully!\nYour Ticket ID is #${ticketID}`);
        event.target.reset();
    })
    .catch(() => alert("Error submitting ticket. Please try again."));
}
</script>

</body>
</html>
