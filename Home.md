```
[6/12/15, 11:33:00 AM] Reina Camacho: As you know Giordon created the xAOD tagger tool for Z/W bosons
[6/12/15, 11:33:29 AM] Reina Camacho: and we have been discussing about the possibility of putting together a similar tool for Higgs
[6/12/15, 11:33:53 AM] Reina Camacho: that could be included in JetSubstructureUtils as well and made available for analysers
[6/12/15, 11:35:01 AM] Reina Camacho: one of the main challenges is that such a tool would not only need information about the jet, but it would also need the muon collection, the track jets and b-tagging container for track jets
[6/12/15, 11:36:34 AM] Reina Camacho: Giordon, do you think such a thing can be put together?
[6/12/15, 11:36:43 AM] Giordon Stark: It wouldn't belong in JSSU though.
[6/12/15, 11:36:50 AM] Giordon Stark: This would have to be a standalone tool.
[6/12/15, 11:37:24 AM] Reina Camacho: Why can it be included in JSSU?
[6/12/15, 11:37:33 AM] Reina Camacho: You don’t have access to all these collections?
[6/12/15, 11:37:58 AM] Giordon Stark: It adds some extra dependencies that JSSU doesn't have (particularly btagging and tracks)
[6/12/15, 11:38:32 AM] makagan: OK, we could start by making it a stand alone package then
[6/12/15, 11:38:52 AM] Giordon Stark: I'll ask Miles if he thinks it should be standalone, but I have a feeling he might shy away from including it.
[6/12/15, 11:39:59 AM] makagan: but regardless of the place in which it lives, such a package should be possible I would guess
[6/12/15, 11:40:15 AM] Giordon Stark: It should be.
[6/12/15, 11:40:33 AM] Giordon Stark: Do the muons, jets need calibrations, overlap removals, etc?
[6/12/15, 11:40:42 AM] makagan: yes
[6/12/15, 11:40:45 AM] Reina Camacho: yes
[6/12/15, 11:40:52 AM] Giordon Stark: Is this up to the user?
[6/12/15, 11:41:19 AM] Reina Camacho: we should not leave the analysers to deal with overlap removals and matching…it can generate different implementations from user to user
[6/12/15, 11:41:32 AM] makagan: agreed
[6/12/15, 11:41:41 AM] makagan: we can do the matching we want
[6/12/15, 11:42:05 AM] makagan: and then perhaps an analyzer could know which muons were used (so that they can avoid using them elsewhere)
[6/12/15, 11:42:30 AM] makagan: does that seem reasonable?
[6/12/15, 11:42:49 AM] zqhsfz: We can build a link from jet to the matched muons
[6/12/15, 11:42:54 AM] zqhsfz: inside the tool
[6/12/15, 11:43:16 AM] Giordon Stark: zqhsfz - you could, links are notoriously trick for users since it looks something like
[6/12/15, 11:43:36 AM] Giordon Stark: `ElementLink<DataVector<xAOD::Jet>>`
[6/12/15, 11:44:16 AM] zqhsfz: yes ... but I remember there is a function "getAssociatedObjects<xAOD::Muon>("abc")"
[6/12/15, 11:44:22 AM] zqhsfz: for xAOD::Jet
[6/12/15, 11:45:09 AM] Giordon Stark: yep,

template<typename T>
std::vector<const T*> getAssociatedObjects( const std::string &name) const ;

[6/12/15, 11:45:48 AM] zqhsfz: Right, that's what I mean. So I guess it should be easy for user to find the link?
[6/12/15, 11:46:36 AM] Giordon Stark: Maybe, I'll have to mess with it.
[6/12/15, 11:46:46 AM] Giordon Stark: There is the corresponding `setAssociatedObjects` so it is possible.
[6/12/15, 11:47:06 AM] Giordon Stark: I'm thinking a standalone tool is best since this is going to be largely more complicated than calculating something about substructure and then returning a result.
[6/12/15, 11:48:11 AM] Reina Camacho: Qi, maybe it is better to explain to Giordon how the tagger works and the order of the cuts
[6/12/15, 11:48:22 AM] Reina Camacho: so he gets a better idea of what could be done
[6/12/15, 11:48:30 AM] zqhsfz: Oh, sure
[6/12/15, 11:50:41 AM] zqhsfz: So for a given fat jet, we first find all AntiKt2TrackJets associated to it, and then b-tag the two leading track-jets. If both leading track-jets are b-tagged, we try to match the muon (if any) to these b-tagged track-jets. Then we can correct the fat-jet mass by putting matched muon back. After this, we set a cut on the corrected fat jet mass. Eventually, we cut on the D2 of fat-jet.
[6/12/15, 11:51:42 AM] Reina Camacho: This tool should provide (until now, and it could change) three different working points
[6/12/15, 11:52:25 AM] Giordon Stark: does the D2 need to be recalculated using the muon+jet constituents?
[6/12/15, 11:52:33 AM] zqhsfz: no
[6/12/15, 11:52:41 AM] zqhsfz: only use calorimeter constituents
[6/12/15, 11:53:01 AM] Giordon Stark: LC fat jets?
[6/12/15, 11:53:05 AM] zqhsfz: yes
[6/12/15, 11:53:06 AM] makagan: yes
[6/12/15, 11:53:16 AM] Reina Camacho: the same collection used for W and top tagging
[6/12/15, 11:53:50 AM] makagan: also, if more than 1 muon matches a track jet (within the radius of the track jet), only use the muon closest in DR
[6/12/15, 11:56:02 AM] Giordon Stark: Does the tool need to be in the Derivation Framework?
[6/12/15, 11:56:16 AM] makagan: df?
[6/12/15, 11:56:20 AM] Reina Camacho: DF??
[6/12/15, 11:56:37 AM] makagan: good question
[6/12/15, 11:56:53 AM] Giordon Stark: DF = Derivation Framework.
[6/12/15, 11:57:08 AM] makagan: we hadn't discussed that yet
[6/12/15, 11:57:15 AM] makagan: is W-tagger in DF?
[6/12/15, 11:57:27 AM] Giordon Stark: It is automatically. But the current implementation is not.
[6/12/15, 11:57:33 AM] Reina Camacho: But we would like to use it in the derivation production
[6/12/15, 11:57:52 AM] Reina Camacho: Sorry, we would like to run it over the derivations
[6/12/15, 11:57:59 AM] makagan: @ Reina, you mean adding this variable to large-R jets during derivation?
[6/12/15, 11:58:03 AM] makagan: ah, ok, so only after
[6/12/15, 11:58:11 AM] Giordon Stark: I think she just wants it in standalone analyses.
[6/12/15, 11:58:17 AM] Giordon Stark: That would be easier to whip up actually.
[6/12/15, 11:58:24 AM] makagan: ok, sounds reasonable
[6/12/15, 11:58:26 AM] Giordon Stark: https://github.com/kratsg/xAODJetReclustering
[6/12/15, 11:58:34 AM] Giordon Stark: I wrote a JetReclusteringTool so I can copy the structure from that.
[6/12/15, 11:59:09 AM] makagan: excellent
[6/12/15, 11:59:16 AM] Giordon Stark: So here's how it should work, at least the way I'm thinking.
[6/12/15, 11:59:30 AM] Giordon Stark: The user specifies the fat jet to use, via the name of the container in TStore/TEvent
[6/12/15, 11:59:37 AM] Giordon Stark: as part of the tool's initialization
[6/12/15, 12:00:54 PM] Giordon Stark: then tool->execute() will pull the muons, track-jets, do overlap removal, b-tagging, DR matching, mass cut, D2 cut, and (build up various decorations | or | create new containers).
[6/12/15, 12:01:09 PM] makagan: yes
[6/12/15, 12:01:28 PM] makagan: so after tool runs, we can check each fat jet and ask if it passed the "tagger"
[6/12/15, 12:01:42 PM] Giordon Stark: well, it would run it for you.
[6/12/15, 12:01:50 PM] Giordon Stark: so you would presumably just pull the jet container
[6/12/15, 12:01:53 PM] Giordon Stark: and check decorations
[6/12/15, 12:02:02 PM] Giordon Stark: no need for a bool result(*jet)
[6/12/15, 12:02:04 PM] makagan: yes, and dress the jet with some variable.. exactly.  or create a new collection of H-jets
[6/12/15, 12:02:05 PM] Giordon Stark: like boson-tagging.
[6/12/15, 12:02:20 PM] makagan: yes, like jet->IsHtagged()
[6/12/15, 12:02:20 PM] Reina Camacho: no no, we should be able to check jet-by-jet not the entire jet collection
[6/12/15, 12:02:28 PM] makagan: or similar
[6/12/15, 12:02:31 PM] Giordon Stark: We could make a new collection of H-jets, which might be easier for the user.
[6/12/15, 12:02:57 PM] Giordon Stark: And the link to the track jets and muons associated for the higgs tagging.
[6/12/15, 12:03:04 PM] makagan: At the moment, I am not sure
[6/12/15, 12:03:08 PM] Giordon Stark: jet->IsHtagged() is impossible.
[6/12/15, 12:03:14 PM] makagan: (by the way, track jets are already linked to fat jets)
[6/12/15, 12:03:27 PM] Giordon Stark: The closest I can get you is 


bool result;
if(!jet->getAttribute("isHtagged", result)){ return "cannot find decoration";}

[6/12/15, 12:03:28 PM] makagan: sure, the accessor is through string manipulations
[6/12/15, 12:03:37 PM] makagan: but about an H-jet collection
[6/12/15, 12:03:49 PM] makagan: many analyses may want to look through all jets
[6/12/15, 12:04:03 PM] makagan: and adding a new collection may make things difficult
[6/12/15, 12:04:21 PM] makagan: i.e. ask the question, are the two leading fat jets H-tagged
[6/12/15, 12:04:23 PM] zqhsfz: can we setup the tool, and use it like : tool->accept(const xAOD::Jet* ) ?
[6/12/15, 12:04:49 PM] Giordon Stark: zqhsfz - you could, but i'm not sure if that's more efficient.
[6/12/15, 12:05:08 PM] makagan: we could, though that would likely be inefficiency as you need to loop through all muons each time
[6/12/15, 12:05:19 PM] makagan: though that may not be so bad
[6/12/15, 12:05:31 PM] makagan: (though linking it to the appropriate b-tag object may be a pain)
[6/12/15, 12:05:34 PM] Giordon Stark: @makagan, you have to do that normally though for DR matching for example.
[6/12/15, 12:05:51 PM] makagan: yup, but only once if you do all jets at the same time
[6/12/15, 12:06:04 PM] Giordon Stark: How so?
[6/12/15, 12:06:14 PM] Giordon Stark: For each jet, you loop over muons and associate it.
[6/12/15, 12:06:16 PM] zqhsfz: I thought the number of loops is the same in both way
[6/12/15, 12:06:21 PM] makagan: hmm
[6/12/15, 12:06:23 PM] makagan: could be right
[6/12/15, 12:06:46 PM] Giordon Stark: well, could minimize the loop by looping over jets and not muons
[6/12/15, 12:07:04 PM] makagan: maybe, and may help keep track of which muons get used
[6/12/15, 12:07:05 PM] makagan: but indeed
[6/12/15, 12:07:17 PM] makagan: approximately the same.  How about in terms of b-tagging?
[6/12/15, 12:07:31 PM] Giordon Stark: yeah, it's probably easier to run the b-tagging once.
[6/12/15, 12:07:34 PM] Reina Camacho: Keeping track of the muons used is necessary…We should not use muons twice
[6/12/15, 12:07:35 PM] Giordon Stark: it would be run multiple times.
[6/12/15, 12:07:40 PM] Giordon Stark: maybe.
[6/12/15, 12:07:45 PM] Giordon Stark: b-tagging is done on the track jets.
[6/12/15, 12:07:57 PM] makagan: well, b-tagging should be done already.  we just need to be able to access the b-tagging outputs for the correct jets
[6/12/15, 12:08:18 PM] Giordon Stark: trackJet->btagging()->MV1_discriminant()
[6/12/15, 12:08:30 PM] makagan: ah, OK, great
[6/12/15, 12:08:49 PM] makagan: do we need to pass the tool the BTagging_AntiKt2TrackJets object?
[6/12/15, 12:09:11 PM] Giordon Stark: no.
[6/12/15, 12:09:15 PM] makagan: great
[6/12/15, 12:09:18 PM] makagan: seems easy enough then
[6/12/15, 12:09:23 PM] Giordon Stark: Tools have their own evtStore() to use
[6/12/15, 12:09:35 PM] Reina Camacho: do we want to specify the track jet collection in the configuration file?
[6/12/15, 12:09:38 PM] Giordon Stark: xAODJetReclustering doesn't take in jets, it just takes in the name of the container to recluster.
[6/12/15, 12:09:40 PM] makagan: (as you can tell, I have spent more time with derivation code than xAOD code recently…  :) )
[6/12/15, 12:10:09 PM] zqhsfz: we could specify the track jet collection name, though the pre-recommendation will recommend only one track-jet collection
[6/12/15, 12:10:28 PM] Giordon Stark: Right, so the tool can be configurable with any configuration in the configuration file
[6/12/15, 12:10:36 PM] makagan: perfect
[6/12/15, 12:10:39 PM] Giordon Stark: configuration file == default across the board
[6/12/15, 12:10:45 PM] Giordon Stark: and then override whatever needs to be overrided.
[6/12/15, 12:11:14 PM] zqhsfz: sounds good
[6/12/15, 12:11:20 PM] Reina Camacho: Let’s specify it…To keep it general…It will give, for now, an error if the user specifies a different track collection
[6/12/15, 12:11:34 PM] makagan: sounds good
[6/12/15, 12:11:57 PM] Giordon Stark: What are we calling the tool?
[6/12/15, 12:12:06 PM] Giordon Stark: xAODHiggsTagger ?
[6/12/15, 12:12:19 PM] makagan: Do we need a boosted in there?
[6/12/15, 12:12:25 PM] Reina Camacho: One more thing Giordon, for the moment we are applying a fixed cut for D2…but it is very likely we will use a pT dependent smooth cut too in the near future
[6/12/15, 12:12:43 PM] Reina Camacho: Do we want to call it Higgs? Or Xbb?
[6/12/15, 12:12:52 PM] Reina Camacho: we need a boosted there, yes :)
[6/12/15, 12:12:58 PM] Giordon Stark: xAODBoostedXbbTagger
[6/12/15, 12:13:00 PM] makagan: xAODBoostedXbbTagger
[6/12/15, 12:13:03 PM] makagan: nice!
[6/12/15, 12:13:12 PM] Giordon Stark: xBXT is the abbreviation. Terrible.
[6/12/15, 12:13:32 PM] makagan: “the BXT" sounds pretty sweet if you ask me
[6/12/15, 12:13:41 PM] Giordon Stark: https://github.com/kratsg/xAODBoostedXbbTagger
[6/12/15, 12:13:45 PM] Giordon Stark: The code will be here.
[6/12/15, 12:13:51 PM] makagan: thanks!
[6/12/15, 12:13:57 PM] zqhsfz: great! Thanks!
[6/12/15, 12:13:59 PM] Giordon Stark: I won't be able to start until next week, wednesday-ish.
[6/12/15, 12:14:15 PM] Giordon Stark: I've got some data, mc15, and optimizations to process and run.
[6/12/15, 12:14:35 PM] makagan: sounds great
[6/12/15, 12:14:38 PM] makagan: thanks for your help!
[6/12/15, 12:15:00 PM] Reina Camacho: Thank you very much!
```