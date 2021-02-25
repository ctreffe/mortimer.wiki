Starting from v0.8.1, Mortimer allows experimenters to check, whether partcipants have
participated in a specific experiment through the route `/participation`.

This feature will be generally used from within alfred3 experiments. It
does not offer any graphical user interface.

We implemented this in a way that allows a maximal level of data protection:
You can only check, whether a specific alias is associated with a 
specific experiment, which means you need to know both the alias and the
experiment id. In the database, we only save a hash of the alias.
Commonly, you will want to use the email address as the alias.

One of the things that is special about this is the fact, that participation
can be checked *across* different mortimer users (*if you know the experiment id*, 
which you can only get from an experiment's owner).

The example below assumes that mortimer runs locally on `http://127.0.0.1:5000`.
In practice, you will have to replace this base path with Mortimers
actual address.

## Register a participation

To register a participation, you send a post request with the used alias
and the experiment ID. For example, using Python's `requests` librarby:

```python
>>> import requests
>>> r = requests.post("http://127.0.0.1:5000/participation", data={"alias": "user1@mail.com", "exp_id": "123"})
```

You can check for success by accessing the request object's status code.
A value of `200` indicates a successful request. A value of `400` means that you have 
sent insufficient data (for example, only an 
alias but no experiment id). 

```python
>>> r.status_code
200
```

If the request was successful, you can investigate the text of the response, which will
show either `'success'` or `'already registered'`.

```python
>>> r.text
'success'
```


## Check participation

To check, whether a participant has been registered in a specific
experiment, you send a get request with the participant's alias and
the experiment id as url parameters. For example, again using Python's
`requests` library:

```python
>>> r = requests.get("http://127.0.0.1:5000/participation", params={"alias": "user1@mail.com", "exp_id": "123"})
```

With this request, you can first check, whether the request was successful
by accessing the status code. A value of `200` indicates that the
request was successful. A value of `400` means that you have sent insufficient
data (for example, only an alias but no experiment id).

```python
>>> r.status_text
200
```

Next, if the request was successful, you can investigate the text of the 
response. A response of `'true'` means that the alias has been registered
for the experiment. A response of `'false'` means that it has not been
registered (or that the alias was not found at all).

```python
>>> r.text
'true'
```