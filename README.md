# Boost make.fun's newest posts on X

Entry for the make.fun bounty `boost-x-daily-20261217-2000`.

`POSTS.json` names four quote posts from @mulan2009. Each one quotes a
different recent @makefunai pool post, AI Renamer, Levla, Drop Studio
and Nimvo, carries @makefunai and one play code, and each quoted post
was liked from the same account before the quote went up.

`main.ts` validates the list and copies `POSTS.json` to the output
directory. Run it locally with:

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

Node 22, standard library only, no network.
