# Basic Terminology

## 1. Computer Network

A `Computer Network` is a digital communication medium which allows nodes to share resources. 

![[Drawing 2026-11-25 17.37.18.excalidraw|690]]
## 2. Host

`Host` is any device which gets an IP Address

Example
>PC, Laptop, Mobile, Server

## 3. Networking

Sharing data and resources in a network is known as `Networking`

## 4. Internet

The `internet` is basically at its is core, a `network of networks`.
Think about it this way, Our home has a `Wifi` network. Our office has a network. Our phone company has a network. Data centers have networks. `ISPs` (Internet service providers) have massive networks.

>The internet is `physical`. The internet is cables. It is hardware

#### The broader picture of the internet

- Nobody owns the internet and everybody owns a piece of it.
- Our ISP: `Jio`, `Airtel`, `BSNL`  owns the cables and equipment that connects our home to a wider network. They own that piece.
- A data center company owns their servers and infrastructure.

#### Question? how am i connected 

My phone is connected to `WiFi`, which is connected to a router, router is to connected to ISP. ISP connects to other via `Submarine cables`.

>Right now, underneath the ocean, there are thousands of kilometers of fiber optic cables connecting continents.

## 5. WWW vs Internet

- `www - World wide web` and `Internet` they are not same, they are different
- Think of the `Internet` as a `Transport system`. It is a massive. global network that moves data from one place to another. The internet itself does not care what that data is. It could be an email. A video call. A file transfer. A Whats app message. The internet just moves the data.
- The `WWW` is one specific application that runs on top of the internet.
- In 1991, a British scientist named `Tim Burner-Lee` built something on top of the internet.
- His idea was very simple, create a system of interlinked documents that anyone could access over the internet using a browser.
- He invented three things to make this work
	- HTML: Language to write and structure documents.
	- HTTP: protocol that defines how those documents are requested and delivered over the internet
	- URL: system to give every document a unique address so anyone could find it.
- If we put these three together we have the `web`. A massive collection of pages, linked to each other, accessible through a browser, delivered over the internet using `HTTP`.

**NOTE**
>The internet is the **`infrastructure`**
>The world wide web is a **`service`** that runs on that infrastructure.

## 6. Client - Server Architecture

![[Pasted image 20261126135252.png]]

- A `client` is anything that makes a request.
- Our browser, mobile app, terminal all are `client`.
- A `server` is anything that listens for request and responds to them.
- A `server` is not some magical machine. A server is just a computer, running software that listens on a port, waiting for incoming requests, and sending back responses.
- Our own laptop can be a server.
- Client sends a request, server process it, server sends back a response.
![[Pasted image 20261126135625.png]]

> A single server handles thousands, sometimes millions of client requests simultaneously.


