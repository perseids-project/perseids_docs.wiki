Instructions for responding to a new request for Pass Through Board ( commit to GitHub upon finalization ):

1. Create the target GitHub repository (or get the URL for it from the person initiating the request)
1. Fork the target GitHub repository to the perseids-proxy-user github user account 
1. Submit an issue to the perseids_docs issues list, supplying the URLs of the target and forked repositories
1. Add the proxy to the app.wsgi for the flask-github-proxy deployment on services.perseids.org and to monitoring setup [ Bridget to do for now, eventually will be in puppet config ]
1. Add the proxy to the agents.yml for the perseids sosol deployment [ Bridget to do for now, eventually will be in puppet config ] 
1. Create the board, specifying the url of the target GitHub repo as the url for the passthrough endpoint [ dependent upon deployment of updated agents.yml in prior step ]
1. Test submission and finalization of a publication through the board.
