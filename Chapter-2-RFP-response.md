Let us now see how Platov S/W Services responded to Dr. Smith's RFP.

Mr Platov was not an expert on EMR integrations, but that little that he knew was enough for him to startresearching "Patient Plus". If he was able to get the data in a sufficient manner from "Patient Plus", he would then feel comfortable taking the project on, since he already knew enough to create a dashboard and populate it with required data.

The main challenge was to ensure that Patient Plus had at least "a" way to expose its appointment data. Mr Platov was trying to avoid breaking into Patient Plus and extracting the data by himself. He was aware that such solution would be fragile and will create a high risk of breaking  whenever there was an update to Patient Plus. If he had to do it, he would think twice before committing to the project and will make sure to explain the risks to Dr. Smith. Mr Platov is a professional and silencing such risks is against his code of conduct.

After spending two hours researching "Patient Plus" and its integration capabilities, Mr. Platov found out that Patient Plus is an open source product, and that the version  Dr. Smith is using can be configured to share the appointments data using REST over HTTP mechanism, and to get access to the data Mr. Platov will need to work through OAuth 2.0 protocol. These were all green lights.

First, being an open source product, Mr Platov would have more insights into how "Patient Plus" works, which can be a great integration benefit (though it not always is). The fact that Patient Plus exposes its appointment data via REST over HTTP allows Mr PLatov to concentrate his efforts on the dashboard and not worry much about how to get appointments from the EMR.

Last, but not least, is the security protocol used by "Patient Plus". OAuth 2.0 is a big improvement over OAuth 1.0 with which Mr Platov had some experience, it was a challenging protocol to use. OAuth 2.0 is "developer-friendly" which raises the success chances of the project.

Having found all that information, Mr. Platov still does not feel confident enough to complete the project. After all, Mr. Platov has not worked with "Patient Plus" before and OAuth 2.0 needs to be learned first.

While trying to decide on how to proceed with the RFP, Mr. Platov chooses to prototype getting the Appointment data from "Patient Plus", as he still has time to respond to Dr. Smith.

Then, thanks to the open source nature of Patient Plus, Mr. Platov successfully sets up his own Patient Plus EMR. The whole process takes another two hours, thanks to clear development installation guide. Another green light for the project. Next, Mr. Platov generates an "Application Programming Interface" document for Appointments which he then uses to create a "client" application, which will try to access the Appointment data from Patient Plus. That takes him another hour.

Mr. Platov configures the client application to connect to Patient Plus. He then activates a method in client application to get data from Patient Plus and ... it works! Great!! Mr. Platov performs a few more requests to his Patient Plus, they all work and Mr. Platov now knows that he can integrate with Patient Plus and do what the project asks for.

With that new knowledge gained from prototyping Mr. Platov is confident in his abilities to deliver the project and sends Dr. Smith his RFP response.