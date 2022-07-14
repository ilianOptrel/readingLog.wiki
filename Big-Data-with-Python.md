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

# Pythonic Programming
- [x] Stackoverflow: [Pythonic](https://stackoverflow.com/questions/25011078/what-does-pythonic-mean)
   - `import this`
- [ ] Towards Data Science: [10 intermediate topics](https://towardsdatascience.com/10-topics-python-intermediate-programmer-should-know-3c865e8533d6)
- [x] Towards Data Science: [magic/dunder functions](https://towardsdatascience.com/how-to-write-awesome-python-classes-f2e1f05e51a9)


# Memory-efficient Programming
- [x] Stackoverflow: [Yield](https://stackoverflow.com/questions/231767/what-does-the-yield-keyword-do?rq=1)
- [ ] Presentation on Generators: [Python_Generators.pdf](https://github.com/ilianOptrel/readingLog/files/9102004/Python_Generators.pdf)
- [ ] Towards Data Science article: [Python Generators](https://towardsdatascience.com/how-to-work-with-python-generators-d30d8d0af7fa)
   - Learnings
      - You can call yield multiple times within a function (in contrast to the return statement)
      - Generator expression: `soun : Iterator[tuple[int, float]] = ((i, i**0.5) for i in range(100) if i % 2)`

# Version Control
- [x] DVC: [Tutorial](https://dvc.org/doc/use-cases/versioning-data-and-model-files/tutorial)