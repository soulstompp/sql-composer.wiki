I can think of some appropriate examples that could help, but almost everything I can think of would almost certainly kick off a loud conversation where none of us learn anything. So considering HR is literally here with us for this conversation, I am going to tread lightly. Instead of the usual words that spark heated emotions, I am going to instead simply pose a question. Who do we write SQL for? 

I am going to calmly and in a hopefully soothing tone propose an answer to that question. And I will write it in the form of an enumerated list, because I have swallowed many a less than fun reality in the form of a listicle (stay with me here; this is entirely human-generated slop). 

## Whom Top #5

1) The RDBMS

We write queries for the RDBMS because it rewrites our queries for us. Depending on the shape of the data (and the physical layout of the data), an RDBMS rewrites the SQL we write within an absurdly small time limit. So we write queries that give the query planner enough context (the tables joined in or a CTE/grouping/window to work with, for example) to create queries that write data at staggering speeds across every reasonable row combination. 

2) The DBA Team 

We write the SQL for the DBAs, I am not going to try to make my own point. If your query ends up on the DBAs least favorite queries list you are going to rewrite the query for the DBA one way or the other. This is probably just reiterating that we write the SQL for the RDBMS because the DBA wins every time when servers are on fire.

Authority through catastrophe aside, they actually have a lot of engine-specific (down to the patch version) knowledge concerning what's happening at the physical level. A little bit of ugly SQL no one wants to deal with could alleviate 80% of your performance issues for now, and you will know to keep an eye out for degradation in those fixes as things are upgraded. DBAs will happily teach you a lot and improve your SQL in exchange for more sleep. 

3) The SQL Strategists

Some of these folks are on the DBA teams but are probably more often software developers. The focus is more on how index push-down across more abstract concepts like multiple joined subqueries could improve performance or wreck it. They reach for De Morgan's law every time they see an OR anywhere.

It also requires going through several queries and putting them together to get one complete answer. Joining in a few tables can actually filter better/faster than a much simpler query in plenty of cases. But finding the query and accounting for its possible permutations gets really difficult fast. I wrote something here a while back about some of this process: https://www.linkedin.com/feed/update/urn:li:activity:7266802404161961984/.

To optimize, you need to work across several problematic data shapes to ensure the optimization you are working on won’t cause infinitely more problems for some other permutation of a specific query. Each variant that the code could generate adds in n permutations that need to be considered while optimizing. So, by writing for the SQL Strategists of your team, you make it possible for the people who could get the most performance out of the codebase’s queries. 

4) The Pipeline

When writing software, we tend to (and definitely should) think about everything from an OLTP standpoint. However, a significant amount of the business logic we get handed down from on high ends up repeated in our ETL processes and throughout several data pipelines. Then the analysts and data developers work with this data, often re-applying the business logic in weird ways that even the designer of the business logic probably would have never imagined. 

There is an entire industry around trying every approach possible to get more people collaborating throughout this pipeline. SQL is written for everyone involved in this pipeline. Any part of this they can use is a point where they can reuse this SQL, or points where constant realignment is needed to keep multiple versions of the same logic up to date. This can actually be ?

5) The Agents

Every role mentioned above, except the RDBMS, is starting to use agents in one way or another. And so, agents, with all of their contextual demands and quirks, will need to be met so that it can serve as a useful tool for all the previously mentioned whoms. As more of these groups collaborate, particularly using agents, they will probably do so in SQL. 

I have spent a year now trying to get agents the exact right context because some shocking degradation in results is due to that. In the case of #Postgres, [Tiger Data (creators of TimescaleDB)](https://www.linkedin.com/company/tigerdata/) has nearly perfected the context needed to write version-specific SQL and DDL that follows the endless lessons they learned the hard way, and I have no interest in re-learning myself. You can read more about their pg-aiguide here: https://www.tigerdata.com/blog/we-taught-ai-to-write-real-postgres-code-open-sourced-it./

## SQLx, SQLx, SeaQuery and SQL Composer

I have heard very few discussions about any of the above (and certainly fewer covering all of the above) when discussing how we interact with a database in our code. I would like to introduce the SQL templating system I keep coming back to work on and have finally published on [crates.io](http://crates.io/) here: https://crates.io/crates/sql-composer. However, first I need to cover a little of what it is intended to work with or around. 

In this spirit, I would like to cover first why I go for Rust’s #SQLx when my code needs to interact with a database. SQLx, particularly when all of your SQL is in files, allows for shareable SQL that is checked at compile time. It’s worth noting that Go’s #SQLx library allows all of these same benefits, although I don't recall it being able to physically store the SQL in files. #SeaQuery is not much harder to use than #SQLx using the raw_query!() macro.

Here is how these two libraries (and many other similar libraries) help to collaborate with the groups listed above:

    Allows for easier identification of problematic queries that the DBA team identified and easily integrated recommended changes.
    Ensure some level of reusability or at least easy knowledge transfer of business logic to everyone working along The Pipeline.
    Agents can read the SQL statement in the form closest to the documentation/skills available to them. I have seen some improvements with Claude CLI when opening the CLI from the ./sql directory and using pg_guide than I have with the whole Rust crate in context, and that is with all SQL and Rust divided out. 

From a Rust perspective, SQL composer should be able to stand on its own in situations where #SQLx or #SeaQuery doesn't fit your needs. The only time I would use it would probably be with #DuckDB since #SQLx doesn’t seem interested in supporting it, and I am not aware of support for #DuckDB in #SeaQuery. However, in most cases, you should reach for your favorite library that already handles raw SQL nicely. 

SQL Composer works as a SQL pre-processor, which allows you to keep the composition logic contained in files that can be shared across multiple projects, even if those projects don’t actually contain any additional code. And this helps to further enable collaboration with these groups as follows: 

    Long helpful prose explaining every detail of a query in the comments. The sqlc templates have # comments that are removed when expanding to SQL. Comments are extremely important for communicating intent, especially to agents, but DBAs don’t love when you send pages of comments per second to their production servers.
    Pair programming with a DBA who isn’t interested in learning every programming language used in the company and imagining what the generated SQL may look like. 

## Sharing business logic with The Pipeline

If you didn’t understand a fair amount of what I am talking about but powered through anyway because you are in one of these groups, you are who I need help from the most. I am trying to figure out how to make these templates accessible to non-developers in a way they would actually deal with SQL. How and where do you think this reuse might be a negative for your work? In particular, I am hoping to come up with tutorials that would be useful to non-developers who are never going to use this in code and then some better tooling to fit those use cases. 

For software developers who don’t use Rust, I need to know how I could make this work for you as well. Most places where there is Rust in production, there are other languages across the company. If you're using most C-based languages the answer is probably almost certainly FFI, which I have yet to verify I have set up. If you are in Go, I would assume you could use embed for the SQL files and then a raw #SQL package like #SQLx (but I have no idea if this is actually good advice). If you use TypeScript, I am kind of itching to play with https://crates.io/crates/tslink and could try putting together a TypeScript module.

I think what is really going to change due to LLMs, once all of the breathless predictions stop getting clicks, is we are all about to cross paths in our day-to-day to work a lot more than we did. We can now boldly cross into new areas of the business armed with all of the knowledge of the world presented to us unreliably. As a software developer, this has actually been the result of many of the big advancements throughout my career: less technical folks being given powerful tools that allow them to enter further into the technical space.

And so, I predict software developers will do exactly what we have always done:

    Identify the new challenges that a technology actively being praised raises.
    Build a vocabulary around the challenge so that it can be (semi-)accurately understood by the people the challenges are going to affect.
    Propose a protocol so that as we cross each other’s paths, we don’t cause problems and know how to handle them when we do.
    Investing far too much emotional energy into arguing about the proposal.
    Agreeing on a protocol while not liking it.
    Investing far too much emotional energy into counter-proposals to the protocol the second that it is released.

It’s a hard process to watch and even less fun to be a part of, but it works. And so, SQL Composer is a proposal for a protocol that can help all of us adapt to our new open cubicle arrangement in one of the areas I think we will be sharing the most.

Originally posted on LinkedIn here: https://www.linkedin.com/pulse/whos-who-sql-kenny-flegal-j2ice/