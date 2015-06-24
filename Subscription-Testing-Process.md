## Table of Contents
**Overview**
* [Overview](Subscription-Testing-Process#overview)

**Subscription Testing Process**
* [Process](Subscription-Testing-Process#process)



## Overview
This page proposes a straightforward process for testing all key functionality of OCL from the point of view of a **Subscription Client**--that is, any external device that will connect to OCL via the API to fetch exports and source updates, and perform basic content updates.

## Process
<ol>

<li>Create user account and record API token
<ul>
<li>From OCL website, sign up for new OCL user account</li>
<li>From your email account, verify your new account</li>
<li>Sign-in to OCL using your new account and browse to your user profile (link is at the top-right)</li>
<li>Record your user's API token from your user profile page</li>
</ul>
</li>


<li>Create new organization and source<ul>

<li>Create new org (e.g. "MyOrg") using the "+" dropdown at top-right -- or from API:
<pre>POST /orgs/</pre>
<pre>
{
    "id": "MyOrg",
    "full_name": "My Organization"
}
</pre></li>

<li>Create new source (e.g. "MySource") using the "Add Source" link on your organization's page -- or from API:
<pre>
POST /orgs/MyOrg/sources/
</pre>
<pre>
{
    "id": "MySource",
    "full_name": "My Source"
}
</pre>
</li>
</ul></li>


<li>Populate source with starter content<ul>

<li>Add minimum of 3 concepts
<pre>
POST /orgs/MyOrg/source/MySource/concepts/
</pre>
<pre>
{
}
</pre>
<pre>
POST /orgs/MyOrg/source/MySource/concepts/
</pre>
<pre>
{
}
</pre><pre>
POST /orgs/MyOrg/source/MySource/concepts/
</pre>
<pre>
{
}
</pre>
</li>

<li>Add minimum of 6 mappings, 1 internal and 1 external mapping per concept
<pre>
POST /orgs/MyOrg/source/MySource/mappings/
</pre>
<pre>
{
}
</pre>
<pre>
POST /orgs/MyOrg/source/MySource/mappings/
</pre>
<pre>
{
}
</pre>
<pre>
POST /orgs/MyOrg/source/MySource/mappings/
</pre>
<pre>
{
}
</pre>
</li>
</ul></li>


<li>Create new source versions<ul>
<li>Fetch automatically created source version and record ID
<pre>
GET /orgs/MyOrg/sources/MySource/versions/
</pre>
<pre>
{
    # source version output goes here
}
</pre>
</li>
<li>Create first new source version setting `previous_version` to `id` from above
<pre>
POST /orgs/CIEL/sources/CIEL/versions/
</pre>
<pre>
{
    "id":"v1.0",
    "previous_version": "5582be2550d61b5538ed694c",
    "description": "CIEL Dictionary release 2015-05-14",
    "released": false
}
</pre></li>

<li>Verify that source version `v1.0` has finished processing --- TODO</li>

<li>After `v1.0` has finished processing, create second new source version setting `previous_version` to `id` from the one you just created - this effectively freezes `v1.0`
<pre>
POST /orgs/CIEL/sources/CIEL/versions/
</pre>
<pre>
{
    "id":"v1.1",
    "previous_version": "v1.0",
    "description": "v1.1 of My Source -- under development",
    "released": false
}
</pre>
</li>

<li>Now release `v1.0`
<pre>
POST /orgs/CIEL/sources/CIEL/v1.0/
</pre>
<pre>
{
    "released": true
}
</pre>
</li>
</ul></li>


<li>Cache export of the newly released export version<ul>

<li>Create and cache the export of source version `v1.0`
<pre>
POST /orgs/MyOrg/sources/MySource/v1.0/export/
</pre>
</li>
</ul></li>

<li>Make changes to concepts and mappings</li>

<li>Fetch changes to source since the export</li>

</ol>




Also note about source versions: 
Unfortunately source versions were not implemented to spec (meaning, they work differently than Github tags) -- so they need a bit of explanation. 
First, the most recent source version is a container of all edits that you make until you create a new source version. Originally, source versions were supposed to be a frozen snapshot in time (like Github tags), but there was something lost in translation with the developer. Meaning, that to create a snapshot that does not change, you must create a new source version (let's call it v9) and then create an additional version (v9-head) which will effectively freeze v9 and cause v9-head to contain all subsequent edits until a new source version is created.
Second, only one source version can be "released" per source (this will be changed in the future).
Third, source versions should always be created with previous_version ID set to the most recent source version and with released = false -- not doing so can corrupt the entire source.