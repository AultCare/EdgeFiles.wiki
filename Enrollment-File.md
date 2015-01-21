The EdgeFiles API project contains the objects you will need to send to the API in order to get a file generated. These are located in the ViewModels folder. To generate an enrollment file you will use the **SubmissionViewModel**, **EnrollmentSubmissionViewModel**, and **EnrollmentDetailsViewModel**.

In order to generate an enrollment file you will have to create an EnrollmentSubmissionViewModel and populate the ExecutionZoneCode, InterfaceControlReleaseNumber, GenerationDateTime, SubmissionTypeCode, IssuerIdentifier, and EnrolleeDetails properties.

The EnrolleeDetails property is a List of EnrollmentDetailsViewModel. This is where you put the data for the member records, as specified in the ICD that CMS has released. This includes the member id, subscriber member id, birth date, gender, HIOS plan ID, coverage start date, coverage end date, maintenance type code, premium amount, and rating area.

Once you have a populated view model you can generate an enrollment file by calling the API. Here's an example of how to call the API:

    public async Task<HttpResponseMessage> GetEnrollmentFile(EnrollmentSubmissionViewModel enrolleeVm)
    {
    	using (var client = new HttpClient())
    	{
    		client.Timeout = new TimeSpan(0, 0, 10, 0);
    		client.BaseAddress = new Uri("http://localhost:8080/");
    		var response = await client.PostAsJsonAsync("/api/Enrollment", enrolleeVm);
    
    		if (!response.IsSuccessStatusCode) return null;
    
    		return response;
    	}
    }

To download the resulting file, see [Downloading a File from the API](https://github.com/AultCare/EdgeFiles/wiki/Downloading-a-File-from-the-API).