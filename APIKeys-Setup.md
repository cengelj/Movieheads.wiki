Copy and paste the following code into a new class named "APIKeys.swift", replacing [API Key Here] with your API key generated from [TMDb](https://developers.themoviedb.org/). 

    import UIKit

    final class APIKeys{
    	static let shared = APIKeys()
    	let key = "[API Key Here]"
    }