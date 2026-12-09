Q: What is a search engine?
A: A program that searches through a database of internet addresses to find resources based on client criteria.

---

Q: Why is the order of web resources displayed by a search engine important?
A: It determines which websites users choose to visit, so high-quality and relevant content should appear at the top.

---

Q: What do search engines rely on to find and display web pages?
A: An index of web pages.

---

C: [Web crawlers], occasionally termed spiders, are programs used by search engines to traverse the internet page by page using links, collecting keywords, phrases, and [metadata] to build an index.

---

Q: What type of information do web crawlers collect from websites to build a search index?
A: Keywords, phrases, and metadata specified by the website owner.

---

Q: What is the purpose of the PageRank algorithm?
A: To rank web pages and determine the order in which they are displayed when a search is conducted.

---

Q: What two factors determine the PageRank of a web page?
A: The number of incoming links it has from other web pages, and the PageRank of the web pages that link to it.

---

C: The PageRank algorithm uses a [directed graph] where web pages are represented as [nodes] and links between them are represented as [arcs].

---

Q: In the directed graph used for PageRank, what do the nodes represent?
A: Web pages.

---

Q: In the directed graph used for PageRank, what do the arcs represent?
A: Links between two web pages.

---

Q: What is the formula for the PageRank algorithm?
A: PageRank(x) = (1 - d) + d * [ (PageRank(T1) / Count(T1)) + ... + (PageRank(Tn) / Count(Tn)) ]

---

C: In the PageRank formula, [d] represents the damping factor, which is usually set to [0.85], and Count(Tn) represents the total count of outbound links from webpage n.

---

Q: What is server-side processing?
A: When a client sends data to a server to be processed, meaning no information is processed on the client computer.

---

Q: What are common server-side scripting languages?
A: SQL and PHP.

---

Q: What are the advantages of server-side processing?
A: It does not require plugins, can perform large calculations faster than clients, is not browser dependent, and is more secure.

---

Q: What is client-side processing?
A: When a client processes data on a local device, meaning all information is processed on the client computer.

---

Q: What is another term for client-side processing?
A: Client-side scripting.

---

Q: What is a common client-side scripting language?
A: JavaScript.

---

Q: What are the advantages of client-side processing?
A: The webpage can immediately respond to user actions, it executes quickly, and it gives developers more control over the behavior and look of the website.
