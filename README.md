require("dotenv").config();
const axios = require("axios");
const { Client, GatewayIntentBits, EmbedBuilder } = require("discord.js");

const DISCORD_TOKEN = process.env.DISCORD_TOKEN;
const CHANNEL_ID = "1516262080704155759";
const SCAN_INTERVAL = 60_000;

const PARAMS = {
  order: "newest_first",
  per_page: 96,
};

const seenIds = new Set();
let isFirstRun = true;
const client = new Client({ intents: [GatewayIntentBits.Guilds] });

async function getCookie() {
  const r = await axios.get("https://www.vinted.fr", {
    headers: { "User-Agent": "Mozilla/5.0 Chrome/120" },
  });
  return r.headers["set-cookie"]?.map(c => c.split(";")[0]).join("; ") || "";
}

async function fetchItems(cookie) {
  const qs = new URLSearchParams(PARAMS).toString();
  const r = await axios.get(`https://www.vinted.fr/api/v2/catalog/items?${qs}`, {
    headers: { "User-Agent": "Mozilla/5.0 Chrome/120", Cookie: cookie, Accept: "application/json" },
  });
  return r.data.items || [];
}

async function sendEmbed(channel, item) {
  const embed = new EmbedBuilder()
    .setColor(0x09b1ba)
    .setTitle(item.title || "Nouvelle annonce")
    .setURL(`https://www.vinted.fr/items/${item.id}`)
    .setDescription(`💰 **${item.price} ${item.currency || "€"}**\n📦 État : ${item.status || "N/A"}\n📏 Taille : ${item.size_title || "N/A"}\n🏷️ Marque : ${item.brand_title || "N/A"}`)
    .setTimestamp()
    .setFooter({ text: `ID ${item.id} • Vinted` });
  if (item.photos?.[0]?.url) embed.setImage(item.photos[0].url);
  if (item.user?.login) embed.setAuthor({ name: `👤 ${item.user.login}`, url: `https://www.vinted.fr/member/${item.user.id}` });
  await channel.send({ embeds: [embed] });
}

async function scan(channel, cookie) {
  try {
    console.log(`[${new Date().toLocaleTimeString()}] Scan...`);
    const items = await fetchItems(cookie);
    if (isFirstRun) {
      items.forEach(i => seenIds.add(i.id));
      console.log(`✅ ${items.length} annonces mémorisées.`);
      isFirstRun = false;
      return cookie;
    }
    const newItems = items.filter(i => !seenIds.has(i.id));
    if (!newItems.length) { console.log("Rien de neuf."); return cookie; }
    console.log(`
