st.subheader("🎡 Tip Roulette")

# Keep the latest result when Streamlit reruns the app.
st.session_state.setdefault("tip_payer", None)
st.session_state.setdefault("player_titles", {})

if not st.session_state.friends:
    st.caption("Add at least one friend to spin!")
elif st.button("Spin for who covers the tip!"):
    names = st.session_state.friends
    winner = random.choice(names)

    # Briefly cycle through names to create a spinning effect.
    spinner = st.empty()
    for _ in range(16):
        spinner.markdown(f"🎡 **{random.choice(names)}...**")
        time.sleep(0.08)

    st.session_state.tip_payer = winner
    st.session_state.player_titles = {
        name: (
            "💸 Big Spender"
            if name == winner
            else random.choice(["🍕 Snack Boss", "🧾 Receipt Detective", "✨ Bill Buddy"])
        )
        for name in names
    }

if st.session_state.tip_payer:
    st.success(f"🎉 {st.session_state.tip_payer} is the Big Spender and covers the tip!")
    st.write("**Player titles**")
    for name, title in st.session_state.player_titles.items():
        st.write(f"{title} — {name}")
