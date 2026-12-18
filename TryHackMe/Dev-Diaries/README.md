# TryHackMe — Dev Diaries

**Room:** [Dev Diaries](https://tryhackme.com/room/devdiaries)  
**Platform:** TryHackMe  
**Category:** OSINT / CTF  
**Difficulty:** Easy

**Medium Walkthrough for More Detailed Version Along With My Thought Process**:[TryHackMe Dev Diaries CTF Walkthrough: Finding Secrets in Git History](https://medium.com/@Geetanjalijhade/tryhackme-dev-diaries-ctf-walkthrough-finding-secrets-in-git-history-fdfde66a5cfe) 

## Objective

Dev Diaries is a TryHackMe CTF challange where we hunt through online development traces to uncover what was left behind. Here, we OSINT through the enitre internet to find the traces but it mainly involves a specific GitHub repository.

![banner](../POCs/DevDiaries.png)

## 1. Subdomain Enumeration

### Que 1 What is the subdomain where the development version of the website is hosted?

![task1](../POCs/taskdev.png)

### Enumeration

I tried searching the given website domain in the search engine but nothing came.

![sitedown](../POCs/sitedowndev.png)

As they already said, without handing over the source code, the developer disappeared. That means, there is a high chance the website was never made publish. So…nothing exists? There is one thing which I love and hate about the internet is that: **The Internet never forgets anything.**

I used [crt.sh](https://crt.sh/) that lets you search through a website’s **Certificate Transparency (CT) Logs** to discover SSL/TLS certificates issued for a domain and **its subdomains.**

**Tool:** crt.sh

So, I go there and simply search the domain we were provided and found it’s subdomain:

![cert](../POCs/crtdev.png)

## 2. GitHub Reconnaissance

### Que 2: What is the GitHub username of the developer?

I searched for the website's name on GitHub and found the associated repository.

**Platform:** GitHub

**Finding:**

![github](../POCs/namedev.png)

## 3. Developer Email Enumeration

### Que 3: What is the developer’s email address?

For this task, I tried searching through this GitHub repo and also looked at its commit history. But instead of finding the email, I found the final flag.

![flag](../POCs/flagdev.png)

So, the answer of the **Que 5: What is the value of the hidden flag?** is here.

Now, I scrolled down this perticuler commit history and found an unexpected comment there:

![cmnt](../POCs/cmntdev.png)

Following the advice, I added `.patch` at the end of the URL and found the email address of the developer.

![email](../POCs/patchfiledev.png)

### Que 4: What reason did the developer mention in the commit history for removing the source code?

For this, I opened a git commit history panel and the title of a perticular history is the answer.

![title](../POCs/comhisdev.png)

## Conclusion

This room demonstrated how publicly available development traces and Git commit history can reveal information that is no longer visible on a live website.
Overall, the whole CTF room was one of the easiest room I have ever come across. Perfect for someone just starting their journey in OSINT.


## References

- [TryHackMe — Dev Diaries](https://tryhackme.com/room/devdiaries)
- [Full Medium Walkthrough](https://medium.com/@Geetanjalijhade/tryhackme-dev-diaries-ctf-walkthrough-finding-secrets-in-git-history-fdfde66a5cfe)
