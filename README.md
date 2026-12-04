<div align="center">

<img src="https://static.wikia.nocookie.net/honkaiimpact3_gamepedia_en/images/f/f2/Herrscher_of_Finality.png/revision/latest/scale-to-width-down/120?cb=20230212190707" height="320" alt="Kiana Kaslana - Herrscher of Finality" />

# KIANA

### *"I will fight for all that is beautiful in the world."*

**A free, open-source Discord bot inspired by Kiana Kaslana from Honkai Impact 3rd,**
**written in Rust and powered by [DiscordRust](https://github.com/Songjag/DiscordRust), a home-grown Discord framework.**

![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)
![Framework](https://img.shields.io/badge/Framework-DiscordRust-7C3AED?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge)

</div>

---

## About

**Kiana** is a fan-made Discord bot built from scratch in Rust.

She is a personal project made for learning, for fun, and for everyone who
loves Kiana Kaslana: a cheerful Valkyrie living inside your Discord server,
ready to answer commands, welcome new members, help admins keep order,
and bring a little bit of Honkai energy to everyday conversations.

Kiana is **free and open source**. Anyone can read the code, learn from it,
fork it, and build their own version.

> This project is currently **in development**. This README is an
> introduction to the project. A full guide with installation steps and the
> final project structure will be added when the bot reaches its first
> public release.

## Who is Kiana Kaslana?

Kiana Kaslana is a playable character in *Honkai Impact 3rd* and one of its
most beloved protagonists.

She starts her journey as a bright, carefree Valkyrie in the **White Comet**
battlesuit, the first battlesuit every Captain receives. Through loss,
sacrifice and growth, she awakens as the **Herrscher of the Void**, rises
again in flames as the **Herrscher of Flamescion**, and finally reaches the
**Herrscher of Finality**, carrying the hopes of everyone who fought
beside her.

That journey, from a clumsy and cheerful girl to someone who fights for all
that is beautiful in the world, is the soul of this bot.

Read more about her on the
[Official Honkai Impact 3 Wiki](https://honkaiimpact3.fandom.com/wiki/Kiana_Kaslana).

## Why Rust, and why DiscordRust?

Most Discord bots are written in Python or JavaScript. Kiana is different:

- **Written in Rust:** fast, memory-safe, and async from top to bottom
- **Powered by DiscordRust:** a lightweight Discord framework written by
  the same author, in the style of discord.py: short, readable,
  attribute-based commands
- **Slash and prefix together:** modern `/slash` commands side by side with
  classic `!` prefix commands, so she feels at home in any server
- **Online database:** her data lives online, not in a local file, so she
  can be hosted anywhere and never loses her memory when she moves

Kiana is both a bot and a showcase: she is the living demo of what
DiscordRust can do.

## Planned features

- Slash, prefix and hybrid commands
- Admin and moderation tools, with logging
- Member join and leave events, with Kiana-themed welcomes
- A separate configuration for every server
- Kiana-themed embeds, replies and assets based on her battlesuits
- Voice and music
- Fun commands inspired by Honkai Impact 3rd

## Planned core commands

| Command | Slash | Description |
| --- | --- | --- |
| `!ping` | `/ping` | Check the bot's response time |
| `!info` | `/info` | About Kiana and the bot |
| `!help` | `/help` | Show all commands |
| `!avatar` | `/avatar` | Show a user's avatar |
| `!ban` | `/ban` | Ban a member, admin only |
| `!kick` | `/kick` | Kick a member, admin only |
| `!clear` | `/clear` | Delete messages in bulk, admin only |

## Credits

- **Character:** Kiana Kaslana, from *Honkai Impact 3rd* by HoYoverse
- **Image and lore reference:** the
  [Official Honkai Impact 3 Wiki](https://honkaiimpact3.fandom.com/wiki/Kiana_Kaslana)
  on Fandom
- **Framework:** [DiscordRust](https://github.com/Songjag/DiscordRust) by Songjag
- **Author:** [Songjag (Weita)](https://github.com/Songjag)

## Disclaimer

Kiana is an unofficial, non-commercial fan project made by a fan, for fans.
It is not affiliated with, endorsed by, or sponsored by HoYoverse or miHoYo.

The source code of this bot is released under the MIT License.
Kiana Kaslana, Honkai Impact 3rd, and all related artwork and assets are
trademarks and copyrighted works of HoYoverse / miHoYo. No copyright
infringement is intended, and no license is granted over those assets
by this repository.

## License

MIT. Free to use, copy, modify and share the code, with credit.

<div align="center">

**Made with Rust, by Songjag (Weita)**

*Fight for all that is beautiful in the world.*

</div>
