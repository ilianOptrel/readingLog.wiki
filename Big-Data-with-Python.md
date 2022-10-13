# General Guidelines

- Collection of very useful slides: [David Beaz](http://www.dabeaz.com/tutorials.html)
- [x] Nature: [Eleven tips for working with large data sets](https://www.nature.com/articles/d41586-020-00062-z)
   1. Cherish your data
   2. Visualize the information
   3. Show your workflow
   4. Use version control
   5. Record metadata
   6. Automate, automate, automate
   7. Make computing time count
   8. Capture your environment
   9. Don’t download the data
   10. Start early
   11. Get help
   - Linked articles & tools:
      - [x] [Dat](https://docs.datproject.org/docs/intro) VCS for bit data

- [x] Medium: [17 Strategies for Dealing with Data, Big Data, and Even Bigger Data](https://towardsdatascience.com/17-strategies-for-dealing-with-data-big-data-and-even-bigger-data-283426c7d260)
   - Any size
      - Avoid nested loops
      - Use list comprehensions
      - In pandas, use built-in vectorized functions
   - Millions of rows
      - Explore subsets of your data
      - Use `usecols`
      - [Use `dtypes` efficiently](https://pandas.pydata.org/pandas-docs/stable/user_guide/scale.html#use-efficient-datatypes)
      - Parallelize model training in scikit-learn
      - [Save pandas DataFrames in feather or pickle](https://mobile.twitter.com/marskar/status/1296833212568735751)
      - Use `ps.eval`
   - Tens of millions of rows: read yourself
   - Linked articles:
      - [ ] Skerritt: [Big O Notation](https://skerritt.blog/big-o/)
      - [ ] StackAbuse: [Algorithm Analysis](https://stackabuse.com/big-o-notation-and-algorithm-analysis-with-python-examples/)
      - [ ] Pandas: [Enhancing Performance](https://pandas.pydata.org/pandas-docs/stable/user_guide/enhancingperf.html)


# Memory-efficient Programming: Generators
- [x] Stackoverflow: [Yield](https://stackoverflow.com/questions/231767/what-does-the-yield-keyword-do?rq=1)
- [ ] Presentation on Generators: [Python_Generators.pdf](https://github.com/ilianOptrel/readingLog/files/9102004/Python_Generators.pdf)
- [ ] Towards Data Science: [Python Generators](https://towardsdatascience.com/how-to-work-with-python-generators-d30d8d0af7fa)
   - Learnings
      - You can call yield multiple times within a function (in contrast to the return statement)
      - Generator expression: `soun : Iterator[tuple[int, float]] = ((i, i**0.5) for i in range(100) if i % 2)`
- [x] Towards Data Science: [Implementing a Data Pipeline](https://towardsdatascience.com/implementing-a-data-pipeline-by-chaining-python-iterators-b5887c2f0ec6)
   - A gotcha that hit me, and you should pay attention to, is that if you exhaust the iterator in an intermediate transformation, for instance if you write something like list(items), then all the items will be loaded into memory at that spot. 
- [ ] Medium: [Building a Data Pipeline](https://medium.com/analytics-vidhya/building-a-data-pipeline-with-python-generators-a80a4d19019e)
- [ ] Medium: [Data Processing Pipelines](https://betterprogramming.pub/3-data-processing-pipelines-you-can-build-with-python-generators-dc0d2019b177)

# SQL
- [ ] RealPython: [SQL Libraries](https://realpython.com/python-sql-libraries/)

# Data management
- [x] Inovex: [Comparison of Data Versioning Tools](https://www.inovex.de/de/blog/machine-learning-model-management/)
   - DVC vs. MLflow
- [ ] DVC: [Data Version Control](https://dvc.org/doc/use-cases/versioning-data-and-model-files/tutorial)
- [x] Kedro: [Layered Data-engineering](https://kedro.readthedocs.io/en/stable/faq/faq.html#what-is-data-engineering-convention)
   - [ ] [Introduction to Kedro training with Joel Schwarzmann](https://www.youtube.com/watch?v=NU7LmDZGb6E)
- [x] Medium: [The importance of layered thinking in data engineering](https://towardsdatascience.com/the-importance-of-layered-thinking-in-data-engineering-a09f685edc71)
- Alternatives to Kedro
   - [ ] [MLflow](https://mlflow.org/)
   - [ ] [dagster](https://dagster.io/)
   - [ ] [Apache Airflow](https://airflow.apache.org/docs/apache-airflow/stable/howto/set-up-database.html)

# Visualization with Plotly
- [Displaying figures](https://plotly.com/python/renderers/)
   - The renderers framework is a generalization of the plotly.offline.iplot and plotly.offline.plot functions that were the recommended way to display figures prior to plotly.py version 4.
- [ipywidgets](https://ipywidgets.readthedocs.io/en/stable/examples/Widget%20Basics.html)
   - [notebooks](https://github.com/jupyter-widgets/tutorial/tree/main/notebooks)
- [how to create a plot without using express](https://plotly.com/python/ipython-notebook-tutorial/)
```python
layout = go.Layout(title="Average Earnings for Graduates",
                xaxis=dict(title='School'),
                yaxis=dict(title='Salary (in thousands)'))

fig = go.Figure(data=data, layout=layout)
```

# ML with ScikitLearn
- [ ] [ScikitLearn API](https://scikit-learn.org/stable/developers/develop.html)
   - The main motivation to make a class compatible to the scikit-learn estimator interface: [GridSearchCV](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GridSearchCV.html) and [Pipeline](https://scikit-learn.org/stable/modules/generated/sklearn.pipeline.Pipeline.html#sklearn.pipeline.Pipeline)
- [ ] [User Guide: create your own scikit-learn estimator](https://sklearn-template.readthedocs.io/en/latest/user_guide.html#user-guide)
- [ ] [Project Template](https://github.com/ilianOptrel/ScikitLearnTemplate) along with [QuickStart Guide](https://sklearn-template.readthedocs.io/en/latest/quick_start.html)