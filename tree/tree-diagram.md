```mermaid
flowchart TD
    START([🌙 START\nGood evening. Two minutes.])
    START --> A1_OPEN

    subgraph AXIS1["AXIS 1 — Locus  ·  Victim ↔ Victor"]
        A1_OPEN{{"❓ A1_OPEN\nIf today had a weather report, what would it say?"}}
        A1_D1{{"🔀 A1_D1\nDecision"}}
        A1_Q_AGENCY_HIGH{{"❓ A1_Q_AGENCY_HIGH\nWhen something worked — what's the honest reason?"}}
        A1_Q_AGENCY_LOW{{"❓ A1_Q_AGENCY_LOW\nWhen things got difficult — what was your first move?"}}
        A1_Q2_INT{{"❓ A1_Q2_INT\nWhen things didn't go as planned — what did you tell yourself?"}}
        A1_Q2_MIX{{"❓ A1_Q2_MIX\nWhen the hard part happened — where did your attention go?"}}
        A1_Q2_EXT{{"❓ A1_Q2_EXT\nWas there a single decision today that was entirely yours?"}}
        A1_R_VICTOR["💡 A1_R_VICTOR\nYou stayed in the driver's seat."]
        A1_R_MIXED["💡 A1_R_MIXED\nToday was a mix — some you drove, some drove you."]
        A1_R_VICTIM["💡 A1_R_VICTIM\nToday pulled hard. That's a real feeling."]
    end

    A1_OPEN -->|clear / overcast| A1_D1
    A1_OPEN -->|stormy / foggy| A1_D1
    A1_D1 -->|clear, overcast| A1_Q_AGENCY_HIGH
    A1_D1 -->|stormy, foggy| A1_Q_AGENCY_LOW
    A1_Q_AGENCY_HIGH -->|planned / adapted| A1_Q2_INT
    A1_Q_AGENCY_HIGH -->|someone helped| A1_Q2_MIX
    A1_Q_AGENCY_HIGH -->|luck| A1_Q2_EXT
    A1_Q_AGENCY_LOW -->|controlled / pushed| A1_Q2_MIX
    A1_Q_AGENCY_LOW -->|waited / stuck| A1_Q2_EXT
    A1_Q2_INT -->|next move / handle it| A1_R_VICTOR
    A1_Q2_INT -->|why me / waiting| A1_R_MIXED
    A1_Q2_MIX -->|still_do / gap| A1_R_MIXED
    A1_Q2_MIX -->|who caused / fairness| A1_R_VICTIM
    A1_Q2_EXT -->|yes_choice| A1_R_MIXED
    A1_Q2_EXT -->|mostly_no / new_frame| A1_R_VICTIM

    BRIDGE_1_2["🌉 BRIDGE_1_2\nYou've looked at how you showed up.\nNow let's look at what you gave."]
    A1_R_VICTOR --> BRIDGE_1_2
    A1_R_MIXED --> BRIDGE_1_2
    A1_R_VICTIM --> BRIDGE_1_2

    subgraph AXIS2["AXIS 2 — Orientation  ·  Entitlement ↔ Contribution"]
        A2_OPEN{{"❓ A2_OPEN\nThink of one interaction. Which of these fits?"}}
        A2_Q_CONTRIB_HIGH{{"❓ A2_Q_CONTRIB_HIGH\nYou helped — what was the actual reason?"}}
        A2_Q_CONTRIB_MED{{"❓ A2_Q_CONTRIB_MED\nCould you have given more, but didn't?"}}
        A2_Q_ENTITLE{{"❓ A2_Q_ENTITLE\nThat feeling of being underrecognized — what did you want?"}}
        A2_Q2_HIGH{{"❓ A2_Q2_HIGH\nWhen you gave — how did it land?"}}
        A2_Q2_MED{{"❓ A2_Q2_MED\nRate today purely on what you gave."}}
        A2_Q2_LOW{{"❓ A2_Q2_LOW\nWhat did you give today that nobody recognized?"}}
        A2_R_CONTRIB["💡 A2_R_CONTRIB\nYou gave — genuinely. That compounds."]
        A2_R_MIXED["💡 A2_R_MIXED\nYou gave and tracked. Both are human."]
        A2_R_ENTITLE["💡 A2_R_ENTITLE\nToday felt like a ledger. There's a door out."]
    end

    BRIDGE_1_2 --> A2_OPEN
    A2_OPEN -->|helped_unasked| A2_Q_CONTRIB_HIGH
    A2_OPEN -->|expected_only| A2_Q_CONTRIB_MED
    A2_OPEN -->|under_recognized / comparing| A2_Q_ENTITLE
    A2_Q_CONTRIB_HIGH -->|natural / capacity| A2_Q2_HIGH
    A2_Q_CONTRIB_HIGH -->|reciprocity / optics| A2_Q2_MED
    A2_Q_CONTRIB_MED -->|noticed_gap / too_tired / own_scope| A2_Q2_MED
    A2_Q_CONTRIB_MED -->|full_plate| A2_Q2_HIGH
    A2_Q_ENTITLE -->|ack / fairness / both| A2_Q2_LOW
    A2_Q_ENTITLE -->|unsure| A2_Q2_MED
    A2_Q2_HIGH -->|noticed / moved_on| A2_R_CONTRIB
    A2_Q2_HIGH -->|no_notice| A2_R_MIXED
    A2_Q2_MED -->|gave_best| A2_R_CONTRIB
    A2_Q2_MED -->|gave_adequate| A2_R_MIXED
    A2_Q2_MED -->|held_back| A2_R_ENTITLE
    A2_Q2_LOW -->|carried_lot / something_small| A2_R_MIXED
    A2_Q2_LOW -->|waiting| A2_R_ENTITLE

    BRIDGE_2_3["🌉 BRIDGE_2_3\nWho else was in your day?"]
    A2_R_CONTRIB --> BRIDGE_2_3
    A2_R_MIXED --> BRIDGE_2_3
    A2_R_ENTITLE --> BRIDGE_2_3

    subgraph AXIS3["AXIS 3 — Radius  ·  Self-Centric ↔ Altrocentric"]
        A3_OPEN{{"❓ A3_OPEN\nToday's hardest moment — who comes to mind?"}}
        A3_Q_SELF{{"❓ A3_Q_SELF\nWere you aware of anyone else in the room?"}}
        A3_Q_ALTRO{{"❓ A3_Q_ALTRO\nYou named someone else — what did you do with that?"}}
        A3_Q2_SELF{{"❓ A3_Q2_SELF\nWas there a moment to widen the frame — but the thought didn't arrive?"}}
        A3_Q2_ALTRO{{"❓ A3_Q2_ALTRO\nNoticing others — does it make your day heavier or lighter?"}}
        A3_R_ALTRO["💡 A3_R_ALTRO\nYou moved beyond your own frame. Self-transcendence."]
        A3_R_MIXED["💡 A3_R_MIXED\nThe frame expanded at moments; contracted at others."]
        A3_R_SELF["💡 A3_R_SELF\nToday was yours. Try widening tomorrow."]
    end

    BRIDGE_2_3 --> A3_OPEN
    A3_OPEN -->|self| A3_Q_SELF
    A3_OPEN -->|team / specific_person / customer| A3_Q_ALTRO
    A3_Q_SELF -->|fully_own / aware_constrained| A3_Q2_SELF
    A3_Q_SELF -->|checked_in| A3_Q2_ALTRO
    A3_Q_ALTRO -->|acted / noticed_held| A3_Q2_ALTRO
    A3_Q_ALTRO -->|moved_on / added_weight| A3_Q2_SELF
    A3_Q2_SELF -->|see_it_now| A3_R_MIXED
    A3_Q2_SELF -->|hard_to_notice / overloaded| A3_R_SELF
    A3_Q2_ALTRO -->|lighter / neutral| A3_R_ALTRO
    A3_Q2_ALTRO -->|heavier| A3_R_MIXED

    A3_D_SUMMARY{{"🔀 A3_D_SUMMARY\nSignal tally — determine dominant persona"}}
    A3_R_ALTRO --> A3_D_SUMMARY
    A3_R_MIXED --> A3_D_SUMMARY
    A3_R_SELF --> A3_D_SUMMARY

    SUMMARY_VCA["📋 SUMMARY_VCA\nVictor · Contributor · Altrocentric"]
    SUMMARY_VES["📋 SUMMARY_VES\nVictim · Entitled · Self-Centric"]
    SUMMARY_MIX["📋 SUMMARY_MIX\nMixed — interpolated from signals"]

    A3_D_SUMMARY -->|all internal + contribution + altrocentric| SUMMARY_VCA
    A3_D_SUMMARY -->|all external + entitlement + self| SUMMARY_VES
    A3_D_SUMMARY -->|everything else| SUMMARY_MIX

    END(["🌙 END\nSee you tomorrow."])
    SUMMARY_VCA --> END
    SUMMARY_VES --> END
    SUMMARY_MIX --> END

    style START fill:#f5f0e8,stroke:#c4956a,color:#1a1814
    style END fill:#f5f0e8,stroke:#c4956a,color:#1a1814
    style BRIDGE_1_2 fill:#fdf8f0,stroke:#d4c9b5,color:#8a7d6b
    style BRIDGE_2_3 fill:#fdf8f0,stroke:#d4c9b5,color:#8a7d6b
    style AXIS1 fill:#fdf9f5,stroke:#7a5c44
    style AXIS2 fill:#f5faf4,stroke:#4a6741
    style AXIS3 fill:#f4f8fc,stroke:#3d5a7a
    style A1_R_VICTOR fill:#edf4ea,stroke:#4a6741
    style A1_R_MIXED fill:#fdf8f0,stroke:#c4956a
    style A1_R_VICTIM fill:#fdf4f0,stroke:#a05040
    style A2_R_CONTRIB fill:#edf4ea,stroke:#4a6741
    style A2_R_MIXED fill:#fdf8f0,stroke:#c4956a
    style A2_R_ENTITLE fill:#fdf4f0,stroke:#a05040
    style A3_R_ALTRO fill:#edf4ea,stroke:#4a6741
    style A3_R_MIXED fill:#fdf8f0,stroke:#c4956a
    style A3_R_SELF fill:#fdf4f0,stroke:#a05040
    style SUMMARY_VCA fill:#edf4ea,stroke:#4a6741,color:#1a1814
    style SUMMARY_VES fill:#fdf4f0,stroke:#a05040,color:#1a1814
    style SUMMARY_MIX fill:#fdf8f0,stroke:#c4956a,color:#1a1814
```
