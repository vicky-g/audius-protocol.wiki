We use API signing to verify the identities of our service providers, Discovery Provider and Creator Node. These two types of service providers adhere to the following high level steps to implement API signing:

To generate the signature, we need to:
1. Sort then hash the endpoint response data along with a timestamp of when the data was queried
2. Generate a signature using that hash and the service provider's private key
3. Append the data, signature, timestamp, and metadata to the response
 
To verify the service provider's identity using the signature:
1. Sort then hash the data and timestamp from the response
2. Recover the public wallet address using the hashed data and signature from the response
3. Verify that the public wallet address matches the expected wallet address


### Discovery Provider

All endpoint responses are formatted in the with the logic from `api_helpers.py`. Each query response is set in a dictionary under the key `data`. In that same response dictionary, a timestamp of when the endpoint was accessed is also appended under the key `timestamp`. This timestamp follows the ISO 8601 format.
```
{
    data: {**query_response},
    timestamp: <YYYY-MM-DDTHH:mm:ss.sssZ>, 
}
```
This dictionary is sorted, then hashed using keccak256 algorithm. The resulting hash and the service provider's private key (set from its configuration), is used to generate the signature. Once the signature is generated, the signature, timestamp, data, and metadata are appended to the response dictionary. The response dictionary is then serialized into a JSON object as the endpoint response.

Each successful endpoint response follows this structure:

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

All endpoint responses are formatted in the file `apiHelpers.js`. Each query response is set in an object under the key `data`. This object is sorted, hashed using keccak256, and signed with the service provider's private key set in the configuration.

The query response is also duplicated and set in the endpoint response without the `data` key. Some metadata fields are also populated into the response. Each endpoint response ultimately follows this structure:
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
All Discovery Provider and Creator Node request responses are processed using our npm package called `@audius/libs`. In this npm package, we can recover the public wallet addresses with each request response using the method `recoverWallet()` in the file `apiSigning.js`. In that method, the data is restructured to this following format:

```
{
    data: response.data,
    timestamp: response.timestamp
}
```

Once the data is structured, it is sorted, hashed using keccak256, and passed along with `response.signature` to the Web3 recovery method. If the recovered wallet address does not match that of the expected wallet address, an error will be thrown and then logged.