
# Day 24 – Delegate AI: REST API Integration, Web Search & Web Scraping
**Date:** 25th July 2026

## Overview

Today's session focused on understanding how Python applications can access information from external sources through REST APIs and web scraping techniques.

We explored how modern AI-powered applications retrieve information from the internet instead of depending only on locally stored data. The session introduced the Requests library, which allows Python applications to communicate with external APIs, and BeautifulSoup, which is used to extract useful information from HTML web pages.

We also worked with the Serper Search API to understand how search engines can be integrated into Python applications. By processing the search results returned by the API, we learned how applications can collect relevant information from online sources and make it available for further processing.

This session was particularly useful for understanding how external information retrieval can improve the capabilities of AI agents.

## Objectives of the Session

The main objectives of today's session were:

- To understand the concept and working of REST APIs.
- To learn how Python communicates with external APIs using the Requests library.
- To understand how data is exchanged through JSON requests and responses.
- To explore the integration of the Serper Search API.
- To learn how to process and extract structured search results.
- To understand the fundamentals of web scraping.
- To explore BeautifulSoup for extracting information from HTML pages.
- To identify the difference between API-based data retrieval and web scraping.

## Topics Covered

### 1. Introduction to REST APIs

The session started with an introduction to REST APIs and their importance in modern software development.

A REST API allows different applications to communicate with each other over the internet. It provides a standard way for a client application to request information from a server and receive a response.

We discussed how APIs are used to connect Python applications with external services and retrieve information whenever required.

Key concepts covered:

- Understanding the meaning of an API.
- Introduction to REST architecture.
- Understanding client-server communication.
- Learning how applications send requests to external services.
- Understanding how servers return responses.
- Exploring the importance of APIs in application development.

### 2. Using the Requests Library in Python

We explored the Requests library, which makes it easier to send HTTP requests from Python applications.

Using this library, a Python program can communicate with external servers and retrieve information from different online services.

The session covered:

- Understanding HTTP requests.
- Introduction to GET and POST requests.
- Sending requests to external API endpoints.
- Handling server responses.
- Understanding HTTP status codes.
- Managing request parameters and headers.

This helped us understand how Python applications interact with external services without requiring manual browser operations.

### 3. Understanding JSON Payloads and Responses

Another important topic was JSON data exchange.

JSON (JavaScript Object Notation) is a commonly used format for transferring structured information between applications.

We learned how API requests can contain JSON payloads and how the server returns structured JSON responses.

Key learning points:

- Understanding JSON objects and key-value pairs.
- Learning how data is sent in API requests.
- Reading JSON responses returned by servers.
- Accessing specific information from structured responses.
- Understanding how JSON makes communication between applications easier.

This knowledge is important because many modern APIs use JSON as their primary data exchange format.

### 4. Integration of Serper Search API

The session also introduced the Serper Search API, which provides access to search engine results through API requests.

We explored how a Python application can send a search query to the API and receive relevant search results in a structured format.

The main activities included:

- Understanding the purpose of the Serper Search API.
- Exploring how search queries are submitted.
- Sending requests to the search API.
- Understanding the JSON response returned by the service.
- Extracting relevant information from search results.
- Processing structured search data for further use.

This demonstrated how external search functionality can be integrated into an AI-powered application.

### 5. Processing Search Results

After retrieving search results, we explored how to extract useful information from the returned data.

API responses may contain several fields, but an application generally needs only specific information.

We learned how structured search results can be processed to identify relevant details such as:

- Search result titles.
- Website links.
- Short descriptions or snippets.
- Relevant information associated with a search query.

This process helps convert raw API responses into information that can be used by other parts of an application.

### 6. Introduction to Web Scraping

The next part of the session focused on web scraping.

Web scraping is a technique used to extract information from websites by accessing and processing their HTML content.

We discussed how websites organize their content using HTML elements and how Python can identify and extract specific information from those elements.

Topics covered:

- Understanding the concept of web scraping.
- Introduction to HTML page structure.
- Understanding HTML tags and elements.
- Identifying useful content within a webpage.
- Extracting information from HTML documents.
- Understanding how scraped information can be processed.

We also discussed that websites may have restrictions on automated access, so scraping should follow their terms of service, robots.txt guidance, and applicable rules.

### 7. Using BeautifulSoup for Web Scraping

We explored BeautifulSoup, a Python library used to parse HTML and XML documents.

It helps developers navigate the structure of a webpage and locate the specific elements containing the required information.

The session introduced:

- Understanding the purpose of BeautifulSoup.
- Parsing HTML content.
- Finding elements using HTML tags.
- Identifying elements through class names and IDs.
- Extracting text from selected HTML elements.
- Retrieving links and other relevant page information.

This provided a basic understanding of how websites can be processed programmatically to collect useful information.

### 8. Difference Between API Integration and Web Scraping

One of the important learning points was understanding the difference between consuming an API and scraping a website.

Although both techniques can be used to retrieve online information, their working methods are different.

**API Integration:**

- Retrieves information through predefined API endpoints.
- Usually provides structured responses, commonly in JSON format.
- Requires understanding the API documentation.
- May require API keys or authentication.
- Provides a more organized way to access supported data.

**Web Scraping:**

- Extracts information directly from website content.
- Works by processing HTML documents.
- Requires identifying the relevant page elements.
- May be affected by changes in website structure.
- Must respect website access policies and restrictions.

Understanding this difference helped me identify when each approach can be useful.

## Practical Work Performed

During the practical session, we explored how Python can be used to retrieve and process information from external online sources.

The activities included:

1. Understanding how REST APIs communicate with Python applications.
2. Exploring the Requests library for sending HTTP requests.
3. Understanding GET and POST request methods.
4. Working with JSON payloads and API responses.
5. Exploring the Serper Search API.
6. Sending search queries and retrieving structured results.
7. Extracting relevant details from search responses.
8. Understanding the HTML structure of webpages.
9. Exploring BeautifulSoup for parsing HTML content.
10. Extracting specific information from webpage elements.
11. Comparing API-based information retrieval with web scraping.

## Key Learning Outcomes

By the end of today's session, I learned:

- How Python applications communicate with REST APIs using the Requests library.
- How HTTP requests and responses work.
- How JSON payloads and responses are exchanged between clients and APIs.
- How to retrieve and process search results using the Serper Search API.
- How structured search information can be extracted from API responses.
- The basic working of web scraping.
- How BeautifulSoup helps parse HTML documents.
- How to locate specific HTML elements using tags, classes, and IDs.
- How to extract text and links from webpages.
- The difference between consuming an API and scraping a website.
- How external information sources can improve the capabilities of AI applications.

## Importance of Today's Learning in AI Applications

Today's concepts are particularly useful when developing intelligent applications that need access to updated information from external sources.

An AI agent may need to search for information, retrieve relevant web content, and process the collected data before responding to a user.

REST API integration and web scraping provide different ways of accessing this information.

These techniques can be useful in:

- AI-powered research assistants.
- Intelligent web search applications.
- Automated information collection systems.
- News and content monitoring applications.
- AI-based data analysis tools.
- Intelligent virtual assistants.
- Research and knowledge retrieval systems.

For Delegate AI, these concepts can help expand the application's ability to retrieve external information and support more advanced AI-driven workflows.

## Personal Reflection

Today's session introduced an important capability for AI-powered applications: accessing and retrieving information from external sources.

Before this session, I mainly understood how AI applications work with user inputs and locally stored information. Learning about REST APIs and web scraping helped me understand how applications can collect information directly from online services and websites.

The integration of the Serper Search API was particularly interesting because it demonstrated how search functionality can be added to a Python application. I also gained a better understanding of how BeautifulSoup can extract useful information from HTML pages.

Another important takeaway was learning the difference between API integration and web scraping. Both techniques serve the purpose of retrieving information, but they follow different approaches.

Overall, today's session improved my understanding of Python-based data retrieval and showed how external information sources can make AI agents more capable, dynamic, and useful.


## Conclusion

Today's session provided practical knowledge of accessing external information through REST APIs and web scraping.

By working with the Requests library, Serper Search API, and BeautifulSoup, I gained an understanding of how Python applications can retrieve, process, and extract information from online sources.

These concepts are important for developing AI agents that can gather information dynamically and use external resources to support their operations.

The session strengthened my understanding of API integration and web data extraction while providing a useful foundation for building more intelligent and information-driven applications.
