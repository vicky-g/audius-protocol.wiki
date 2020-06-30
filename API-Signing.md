We use API signing to verify the identities of service providers running Discovery Provider and Creator Node services. These two types of service providers adhere to the following high level steps to implement API signing:

To generate the signature, we need to:
1. Sort then hash the endpoint response along with a timestamp of when the data was queried
2. Generate a signature using that hash and the service provider's private key
3. Append the data, signature, timestamp, and metadata to the response
 
To verify the service provider's identity using the signature:
1. Make a copy of the service provider's response
2. Delete the `signature` key from the copy
3. Sort and hash the copy
4. Recover the public wallet address using the hashed copy and signature from the response
5. Verify that the public wallet address matches the expected wallet address


### Discovery Provider

All endpoint responses are formatted in the with the logic from `api_helpers.py`. Each query response is set in a dictionary under the key `data`. In that same dictionary, a timestamp of when the endpoint was accessed is also appended under the key `timestamp`. Along with these properties, metadata pertaining to the Discovery Provider is also appended to the response dictionary. 

This dictionary is then sorted, converted to a string, and hashed using the keccak256 hashing algorithm. The resulting hash and service provider's `delegatePrivateKey` (set from its configuration) is passed into Web3's `sign_message()` API to generate the signature. Once the signature is generated, it is appended to the dictionary. The response dictionary is then serialized into a JSON object as the endpoint response.

Each successful Discovery Provider response follows this structure:

```
{
  "data": {**query_response},              # the query response spread out under the 'data' key
  "latest_chain_block": 30,                # the latest block on chain
  "latest_indexed_block": 30,              # the latest block indexed               
  "owner_wallet": "0xPublicAddress",       # public wallet address set in the configuration
  "signature": "0xSignatureGenerated",     # the signature generated from API signing in hex
  "success": true,                         # boolean; will be true if successful
  "timestamp": "2020-06-29T19:58:31.961Z", # ISO 8601 format; <YYYY-MM-DDTHH:mm:ss.sssZ>
  "version": "0.3.12",                     # version of the service provider
  **query_response                         # for backwards compatibility, the query response is duplicated without the 'data' key; only 
                                           # present in /health_check, /version, and /block_difference routes and to be eventually deprecated
}
```

### Creator Node

The Creator Node API signing follows a similar pattern to that of the Discovery Provider API signing. 

All endpoint responses are formatted in the file `apiHelpers.js`. Each query response is set in an object under the key `data`, and also  duplicated and set in the object without the `data` key for backwards compatibility. Additional metadata pertaining to the Creator Node is also appended to the object. 

This object is then sorted, converted to a string, and hashed using keccak256. The hash is then passed into Web3's `sign()` API, along with the `delegatePrivateKey` (set from its configuration) to generate the signature. 

Each successful Creator Node response follows this structure:
```
{
  "data": {...queryResponse},                 # the query response spread out under the 'data' key
  "version": "0.3.12",                        # version of the service provider
  "service": "creator-node",                  # the service type
  "owner_wallet": "0xPublicAddress",          # public wallet address set in the configuration
  "timestamp": "2020-06-29T20:58:04.250Z",    # ISO 8601 format; <YYYY-MM-DDTHH:mm:ss.sssZ> 
  "signature": "0xAnotherSignatureGenerated", # the signature generated from API signing in hex 
  ...queryResponse                            # for backwards compatibility, the duplicated query response; to be eventually deprecated
}
```

### Recovery
All Discovery Provider and Creator Node request responses are processed using our npm package called `@audius/libs`. In this npm package, we can recover the public wallet addresses with each request response using the method `recoverWallet()` in the file `apiSigning.js`.

In this method, we pass in the Web3 object and service provider endpoint response. A copy of the service provider response without the `signature` key is made.

Once the data is structured, it is sorted, converted to a string, hashed using keccak256, and passed along with `response.signature` to the Web3 recovery method. If the recovered wallet address does not match that of the expected wallet address, an error will be thrown and then logged.