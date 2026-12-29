# Ahmed “Mido” Tarek

I'm a software engineer in Cairo, Egypt. I'm focusing on backend development with Go and PostgreSQL. I also write C and C++ to learn how networks and memory work.

[LinkedIn](https://www.linkedin.com/in/ahmed-tarek-xmax) · [Portfolio](https://mido191020.github.io)

## What I'm working on

I started [Bayan](https://github.com/Mido191020/bayan-v2) because Arabic text I could read in a browser often came out backwards in my terminal. I'm building it in Go to handle Arabic letters, numbers and English commands on the same line.

One bug I ran into in Gemini CLI was easy to miss. A numbered list looked fine until an item wrapped. Then the end of the sentence appeared above the beginning. My [Gemini CLI proposal](https://github.com/google-gemini/gemini-cli/pull/31087) splits the text into lines before reordering each line for display. I proposed a similar approach for [PDFs in Go](https://github.com/signintech/gopdf/pull/372).

## Projects

* [URL shortener](https://github.com/Mido191020/URL-Shortener) · Node.js, Express, MongoDB  
  Stores a destination URL and redirects requests using a short ID.
* [DNS client and proxy](https://github.com/Mido191020/Build_DNS-_from-_scratch) · C  
  Builds DNS queries byte by byte, parses responses and forwards requests over UDP.
* [Memory allocator](https://github.com/Mido191020/Writing-my-own-malloc) · C++  
  Finds the first block that fits a request, splits it and merges adjacent free blocks when memory is released.

## Other open source work

* [OpenDive](https://github.com/Alezander9/OpenDive/pull/3) · I proposed a way to connect to a custom OpenAI-compatible server. The maintainer implemented the feature and credited me as a co-author.
* [Feynman](https://github.com/steveyeow/Feynman/pull/5) · Improved how chat messages display Arabic alongside English and how Markdown links are parsed.
* [Microsoft vcpkg](https://github.com/microsoft/vcpkg/pull/49566) · Corrected the license metadata for the c-ares package to MIT.

I graduated from Ahram Canadian University in 2025 with a B.Sc. in Computer Science. During my internship at Raya Holding, I built a chat app for computers on the same local network.
