# vigilant-funicular
# Career explore app 
import openai
import streamlit as st

# Set up the API key
openai.api_key = ""

# Path to uploaded logo image
logo_url = "https://i.imgur.com/uwGJe1L.png"

# Display the Logo Title
st.image(logo_url, width=150)
st.title("AI-Powered Career Exploration Tool")

# Function to generate text about job skills using the OpenAI Chat API
def generate_job_skills(job_title):
    messages = [
        {"role": "system", "content": "You are a helpful assistant providing career guidance."},
        {"role": "user", "content": f"Provide an overview of the vital technical knowledge and soft skills required for a '{job_title}' job."}
    ]
    
    completion = openai.ChatCompletion.create(
        model="gpt-4",
        messages=messages,
        temperature=0.7,
        max_tokens=500,
    )
    return completion.choices[0].message['content']

# Function to generate an image of the workspace
def generate_workspace_image(job_title):
    response = openai.Image.create(
        prompt=f"Create a visual representation of a standard workspace environment for someone working as a '{job_title}'.",
        n=1,
        size="1024x1024"
    )
    image_url = response['data'][0]['url']
    return image_url

# Function to generate job market trends using OpenAI GPT-4
def generate_job_market_trends(job_title):
    messages = [
        {"role": "system", "content": "You are a helpful assistant providing career insights."},
        {"role": "user", "content": f"Provide current job market trends, hiring practices, and future growth for a '{job_title}' job."}
    ]
    
    completion = openai.ChatCompletion.create(
        model="gpt-4",
        messages=messages,
        temperature=0.7,
        max_tokens=500,
    )
    return completion.choices[0].message['content']

# Function to generate interview preparation questions and tips
def generate_interview_preparation(job_title):
    messages = [
        {"role": "system", "content": "You are a helpful assistant providing interview guidance."},
        {"role": "user", "content": f"Provide common interview questions and tips for someone interviewing for a '{job_title}' position."}
    ]
    
    completion = openai.ChatCompletion.create(
        model="gpt-4",
        messages=messages,
        temperature=0.7,
        max_tokens=500,
    )
    return completion.choices[0].message['content']

# Tabs for splitting content into different sections
tab1, tab2, tab3 = st.tabs(["Career Insights", "Job Market Trends", "Interview Preparation"])

with tab1:
    with st.expander("Select a job title to explore"):
        # Use radio buttons for job selection
        job_title = st.radio(
            "Choose a job title:",
            (
                "Data Scientist",
                "Software Engineer",
                "Product Manager",
                "UX Designer",
                "Marketing Manager",
                "Sales Executive",
                "Cybersecurity Specialist",
                "AI Researcher",
                "Graphic Designer",
                "Financial Analyst",
                "Mechanical Engineer",
                "Civil Engineer",
                "Human Resources Manager",
                "Content Writer",
                "Operations Manager",
                "Business Analyst",
                "Network Engineer",
                "Biotechnologist",
                "Digital Marketing Specialist"
            )
        )

    # When the user clicks the button
    if st.button("Explore Career"):
        if job_title:
            # Use columns to separate the skills and workspace image
            col1, col2 = st.columns(2)

            # Generate and display job skills in column 1
            skills_info = generate_job_skills(job_title)
            if not skills_info:
                st.error("Failed to generate job skills. Please try again.")
            else:
                with col1:
                    st.subheader("Skills and Competencies:")
                    st.write(skills_info)

            # Generate and display workplace image in column 2
            image_url = generate_workspace_image(job_title)
            if image_url:
                with col2:
                    st.subheader("Typical Workplace Environment:")
                    st.image(image_url)
            else:
                st.error("Failed to generate the workplace environment image. Please try again.")

with tab2:
    st.subheader("Job Market Trends")
    
    if job_title:  # Check if a job title has been selected
        job_market_trends = generate_job_market_trends(job_title)
        if job_market_trends:
            st.write(job_market_trends)
        else:
            st.error("Failed to generate job market trends. Please try again.")
    else:
        st.info("Please select a job title to view the job market trends.")

with tab3:
    st.subheader("Interview Preparation")
    
    if job_title:  # Check if a job title has been selected
        interview_preparation = generate_interview_preparation(job_title)
        if interview_preparation:
            st.write(interview_preparation)
        else:
            st.error("Failed to generate interview preparation content. Please try again.")
    else:
        st.info("Please select a job title to view interview preparation tips.")


