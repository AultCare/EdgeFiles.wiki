Once you make a call to the API, you can download the XML file that is returned from the API by using the class provided below. This will include the correct file name that the EDGE server needs in order to process the file.

    public class DownloadService
    
    	public void DownloadFile(HttpResponseMessage responseMessage)
    	{
    		if (responseMessage == null) return;
    
    		var stream = responseMessage.Content.ReadAsStreamAsync().Result;
    
    		//This controls how many bytes to read at a time and send to the client
    		const int bytesToRead = 10000;
    
    		// Buffer to read bytes in chunk size specified above
    		var buffer = new Byte[bytesToRead];
    
    		// The number of bytes read
    		try
    		{
    			// prepare the response to the client. resp is the client Response
    			var resp = HttpContext.Current.Response;
    
    			//Indicate the type of data being sent
    			resp.ContentType = "application/octet-stream";
    
    			//Name the file
    			resp.AddHeader("Content-Disposition", responseMessage.Content.Headers.ContentDisposition.ToString());
    			resp.AddHeader("Content-Length", stream.Length.ToString(CultureInfo.CurrentCulture));
    
    			int length;
    			do
    			{
    				// Verify that the client is connected.
    				if (resp.IsClientConnected)
    				{
    					// Read data into the buffer.
    					length = stream.Read(buffer, 0, bytesToRead);
    
    					// and write it out to the response's output stream
    					resp.OutputStream.Write(buffer, 0, length);
    
    					// Flush the data
    					resp.Flush();
    
    					//Clear the buffer
    					buffer = new Byte[bytesToRead];
    				}
    				else
    				{
    					// cancel the download if client has disconnected
    					length = -1;
    				}
    			} while (length > 0); //Repeat until no data is read
    		}
    		finally
    		{
    			if (stream != null)
    			{
    				//Close the input stream
    				stream.Close();
    			}
    		}
    	}
    }