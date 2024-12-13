## Introduction

New technologies are allowing for faster sharing of real-time or nearly real-time information on the web. This has created a need for better ways to quickly communicate updates to website users. As a result, new programming approaches and standards are being developed to make working with this real-time data easier for websites and applications.

In this section we will cover the different programming models that emerged to address the near real-time updating of the client view based on the updates that are produced by the server.

* Polling
* Server sent events
* Web sockets

## Polling
Polling is a messaging pattern used in various contexts, including web services, to retrieve data or status updates at regular intervals instead of maintaining a continuous connection. It plays a significant role in scenarios where a client needs to check for new information, such as updates to data, the completion of processes, or the availability of resources.

### **Basic Mechanism**
   - In a typical polling mechanism, a client sends a request to a server at predetermined intervals to check for new information or to see if a condition has been met. 
   - The server then responds with the current status or data, which may involve the latest information or a confirmation of the outcome of a previously initiated operation.

![image](https://github.com/user-attachments/assets/80ac2f5f-ee99-40d8-9caf-7e965b862eb2)

### **Types of Polling**:
   - **Regular Polling**: The client sends requests to the server at fixed time intervals. This can be simple but may lead to inefficiency if the server is rarely updated, causing unnecessary requests.
   - **Long Polling**: The client sends a request, and the server holds the connection open until new data is available or a timeout occurs. This reduces the number of requests made when data is infrequently updated, as the client will only make a new request when it receives a response from the previous one.
   - **Exponential Backoff**: In cases where polling is used to check for success/failure (e.g., job status), the client may increase the time interval between requests after each unsuccessful poll. This approach reduces load on the server while still attempting to retrieve updates.

### **Pros and Cons**:
   - **Advantages**:
     - Simplicity: Polling is straightforward to implement both on the client and server sides.
     - Compatibility: Works effectively in environments where WebSockets or other persistent connections are not feasible.
     - Control: Clients can control the frequency of requests, which can help manage load and performance.

   - **Disadvantages**:
     - Inefficiency: Regular polling can result in many unnecessary requests to the server, leading to wasted bandwidth and resources.
     - Latency: There may be delays in data retrieval, especially with regular polling if updates occur between polling intervals.
     - Scalability: Increased load on the server if many clients poll simultaneously.

### **Use Cases**:
   - Polling is commonly used in scenarios like:
     - **Task Completion Status**: A client might poll a web service to check if a long-running task (e.g., file upload, data processing) has completed.
     - **Data Updates**: Web applications may poll for updates to data sets, such as news feeds, chat messages, or notifications.
     - **Game State**: Multiplayer games may use polling to check for updates to gameplay state from a server.

### **Best Practices**:
   - Implementing efficient polling strategies, such as long polling or exponential backoff, can improve performance.
   - Setting realistic time intervals based on the expected frequency of updates is essential.
   - Monitoring server load and responsiveness can help fine-tune polling intervals.
   - Consider using WebSockets or Server-Sent Events (SSE) as alternatives for real-time updates to reduce the need for polling when feasible.

## Long polling:

Long polling is an enhancement of the traditional polling method used in web applications to achieve real-time data communication between a client and a server. While traditional polling involves the client repeatedly sending requests at regular intervals, long polling is designed to be more efficient by reducing the number of requests made and improving latency in receiving updates.

### Basic mechanism:

![image](https://github.com/user-attachments/assets/f479e51d-7b13-4b3d-892f-e6d2abc282fe)

1. **Client Request**:
   - The client starts by sending an HTTP request to the server, asking for updates or checking if new data is available.

2. **Server Processing**:
   - Instead of immediately responding with the current data (which is what happens in regular polling), the server holds the request open until it has new data to send back or until a certain timeout period expires.
   - If new information arrives during this wait time, the server sends a response back to the client with the data.

3. **Client Response Handling**:
   - When the client receives a response from the server—whether it’s new data or a timeout indication—it processes that response accordingly.
   - After processing the response, the client typically sends a new long poll request back to the server, effectively restarting the cycle.

4. **Server Timeout**:
   - If no new data becomes available within the defined timeout period, the server sends an empty response or an indication that no new data is available to the client.

### Key Characteristics of Long Polling

- **Reduced Request Frequency**: Long polling helps lower the number of requests sent to the server compared to traditional polling, as clients only poll when they have received a response, rather than at regular intervals.
  
- **Improved Responsiveness**: Long polling allows clients to receive new data as soon as it’s available, thus minimizing the latency associated with traditional polling intervals.

- **HTTP-Protocol Based**: Since long polling utilizes standard HTTP requests and responses, it is compatible with existing web infrastructure, including load balancers and proxies.

### Advantages of Long Polling

1. **Efficiency**: Long polling reduces the number of requests made to the server by holding connections open, which is beneficial for both server resources and network bandwidth.

2. **Real-time Interactivity**: By allowing the server to push updates to the client as soon as they’re available, long polling facilitates a more interactive user experience.

3. **Simplicity**: Long polling is straightforward to implement, leveraging existing HTTP technologies without needing specialized protocols or additional infrastructure.

4. **Better Resource Management**: By reducing the total number of open connections due to fewer requests, long polling can help manage server load better than traditional polling strategies.

### Disadvantages of Long Polling

1. **Complexity in Implementation**: While easier than setting up more advanced technologies, long polling introduces some complexity in managing client-server communication and ensuring timely re-establishment of connections.

2. **Holding Connections Open**: The server has to hold connections open, which can lead to resource exhaustion if many clients connect and hold their requests open for extended periods. This can be particularly problematic in high-traffic scenarios.

3. **Latency Under High Load**: If many clients are long polling simultaneously, it can lead to increased latency if the server cannot efficiently manage resources and connections.

4. **Connection Limits**: Many web servers impose limits on the maximum number of concurrent connections, which can become a bottleneck with numerous long-polling clients.

### Use Cases for Long Polling

Long polling is commonly used in scenarios that require real-time updates but do not necessarily justify the complexity of technologies like WebSockets or Server-Sent Events. These use cases include:

- **Chat Applications**: Instant message notifications can be sent as soon as a message is received without the user having to refresh their chat window.
- **Real-time Notifications**: User notifications (such as alerts or updates to feeds) can be sent to clients as soon as they are available.
- **Collaborative Editing**: Applications allowing multiple users to edit documents can use long polling to inform clients of changes made by others in real time.
- **Games**: Multiplayer games can update player states or game status promptly to enhance user experience.

### Conclusion

Long polling strikes a balance between the simplicity of traditional polling and the responsiveness required for real-time applications. While it is not as efficient as newer technologies like WebSockets, it remains a practical choice for offering near-real-time updates in web applications when those technologies are unavailable or difficult to implement. When considering long polling, it is essential to weigh its benefits against potential drawbacks and consider whether it meets the specific needs of the application architecture and workload.

## Server sent events

Server-Sent Events (SSE) is a technology that allows a server to push real-time updates to web clients over a single, long-lived HTTP connection. Unlike traditional polling or even long polling, where the client repeatedly requests updates, SSE enables the server to send updates proactively whenever new data is available. This capability makes SSE particularly useful for applications that require continuous updates, such as news feeds, stock price updates, or chat applications.

### **Basic mechanism**:

![image](https://github.com/user-attachments/assets/66f4fc80-72f8-4094-8d86-9654fabc42ef)

1. **Client Initiation**:
   - The client (typically a web browser) initiates communication by sending an HTTP GET request to the server, specifying that it expects to receive event updates. This is done by setting the appropriate headers to initiate a stream.

2. **Server Response**:
   - The server responds with a stream of data, using the MIME type `text/event-stream`. This indicates that the response will be a continuous stream of events.
   - The server keeps the connection open, allowing it to send update data as it becomes available, without closing the connection after a single response.

3. **Data Format**:
   - The server sends messages in a simple text-based format. Each message consists of one or more lines, typically starting with the keyword `data:` followed by the actual data content. 
   - Messages are separated by a double newline, indicating the end of one event and the start of another. An example message might look like:
     ```
     data: New update available!
     data: More details are on your dashboard.

     ```

4. **Client Handling**:
   - On the client side, JavaScript can be used to handle incoming events using the `EventSource` API. The `EventSource` object listens for messages from the server and can execute specified callback functions when new data is received.
   - This client-side implementation allows seamless integration with existing web technologies. 

5. **Reconnection**:
   - If the connection is lost due to network issues or server-side errors, the `EventSource` automatically attempts to reconnect after a brief delay, helping maintain a continuous connection.

### Key Characteristics

- **Simplicity**: SSE is relatively simple to implement, thanks to its straightforward API and text-based communication format.
  
- **Unidirectional**: SSE is designed for server-to-client communication. Unlike WebSockets, which allow bidirectional communication, SSE is only meant for the server to push updates to the client.

- **Automatic Reconnection**: If the connection is disrupted, the `EventSource` automatically tries to reconnect, ensuring a more resilient application.

- **Text-Based Format**: SSE uses a simple text-based format for messages, making it easy to debug while also keeping the implementation lightweight.

### Advantages

1. **Real-time Updates**: SSE allows the server to push updates to clients in real time, providing a more immediate user experience than polling methods.

2. **Efficient Resource Use**: By maintaining a single open connection, SSE reduces the overhead associated with establishing and tearing down HTTP connections, making better use of server and network resources.

3. **Built-in Reconnection Logic**: The automatic reconnection mechanism simplifies the client-side implementation, ensuring that clients remain connected even after interruptions.

4. **Native Support in Browsers**: Support for the `EventSource` interface is built into modern web browsers, allowing for easy implementation without requiring additional libraries or plugins.

### Disadvantages

**Limited Browser Support**: While most modern browsers like chrome, edge, firefox etc support SSE, it may not be supported in older browsers or certain environments. Internet Explorer does not support SSE, which may be a consideration for applications needing wide compatibility.

**Unidirectional**: Since SSE is unidirectional, if the client needs to send information back to the server, it must do so using a separate channel (e.g., traditional AJAX requests), which can complicate the architecture compared to bidirectional protocols like WebSockets.

**Text-Only Encoding**: SSE only supports text-based data, making it less suited for scenarios that require binary data transfer, which would require encodings like base64 or alternative methods.

**Performance with High Load**: Although SSE efficiently maintains a connection, high user load may create a heavy burden on server resources as each active connection occupies server resources.

**Limited concurrent connections**: There is a limit of 6 concurrent SSE connections per browser tab. This can cause issues when trying to open multiple tabs with SSE connections [1](https://ably.com/blog/websockets-vs-sse).

### Use Cases

- **Live News Feeds**: Continuously updated news articles or alerts can be pushed directly to users without requiring manual refresh.
- **Stock Market Updates**: Financial applications can push real-time stock updates to clients, allowing users to stay informed about market changes.
- **Social Media Notifications**: Applications can notify users of new messages, comments, or likes without them needing to refresh their pages.
- **Real-time Analytics Dashboards**: Business dashboards can dynamically update their displays based on real-time data, keeping users informed about their metrics.
- **Chat Applications**: While more complex real-time messaging may prefer WebSockets, simple notifications or messages could be handled with SSE to reduce overhead.

### Conclusion

Server-Sent Events provide a simple and effective mechanism for real-time data transfer from server to client. They reduce reliance on HTTP polling while offering an intuitive and powerful way for developers to implement live updates in web applications. Given their lightweight nature and built-in reconnection capabilities, they are well-suited for applications that can benefit from unidirectional real-time updates. However, for bidirectional communication needs or scenarios requiring binary data support, alternatives like WebSockets may be more appropriate. Overall, SSE offers a practical solution for enhancing user engagement through timely information delivery.

