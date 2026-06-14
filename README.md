import streamlit as st

job_roles = {
    "Data Scientist": [
        "Python", "Pandas", "NumPy", "Machine Learning",
        "Statistics", "SQL", "Data Visualization"
    ],
    "AI Engineer": [
        "Python", "Deep Learning", "TensorFlow",
        "PyTorch", "Computer Vision", "NLP"
    ],
    "Data Analyst": [
        "Excel", "SQL", "Power BI",
        "Python", "Statistics", "Data Visualization"
    ]
}

st.set_page_config(page_title="AI Skill Gap Analyzer")

st.title("🚀 AI Skill Gap Analyzer")

role = st.selectbox("Select Your Dream Role", list(job_roles.keys()))

user_skills = st.text_area(
    "Enter Your Skills (comma separated)",
    placeholder="Python, SQL, Excel"
)

if st.button("Analyze"):
    skills = [skill.strip() for skill in user_skills.split(",")]

    required = job_roles[role]

    missing = [skill for skill in required if skill not in skills]

    st.subheader("📊 Analysis Result")

    st.write("### Skills You Have")
    st.write(skills)

    st.write("### Missing Skills")
    st.write(missing)

    st.write("### Personalized Roadmap")

    for i, skill in enumerate(missing, start=1):
        st.write(f"{i}. Learn {skill}")

    if not missing:
        st.success("🎉 You are ready for this role!")
