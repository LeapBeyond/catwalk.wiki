This wiki is for:
* **Data scientists** learning to wrap and deploy a model 
* **Data engineers** looking for a way to implement CI/CD pipelines 
* **DevOp engineers** exploring ways to build and deploy model servers

## What is catwalk?

Simply put, `catwalk` is a model wrapping and serving platform (hence the name), for your python data science models. It provides a simple and automated method to wrap and test a generic python-based model into a production-ready, dockerised REST API server.

The `catwalk` package is made for:
* **Data scientists** looking for an efficient and effective way to productionise your model,
* **Data engineers** that want to build, maintain and test production data pipelines, and
* **Infrastructure engineers** exploring ways to deploy data science models to production.

## Core offerings

* Wraps models using a command line tool
* Automatically tests model outputs against test data 
* Models have a single point of configuration
* Trivial to wraps models via a CI/CD pipeline
* Model images can then be integrated and deployed into cloud services (eg. AWS, Azure)

## Comparing catwalk to other packages

`catwalk` is heavily influenced by several industry-leading open source projects (Amazon SageMaker, RedHat OpenShift S2I, DataBricks MLflow and Google Kubeflow).

| Feature | MLflow | Kubeflow | catwalk |
|---|---|---|---|
| Python support | ✔️ | ✔️ | ✔️ | 
| Other languages support | ✔️ | ❌ | <span style="color: green">❌</span> | 
| Model training | ✔️ | ✔️ | ❌ | 
| Model serving | ✔️ | ✔️ | ✔️ | 
| SSL support | ❌ | ✔️ | ✔️ | 
| Docker build | ✔️ | ✔️ | ✔️ | 
| Model deployment | ❌ | ✔️ | ❌ | 
| CLI | ✔️ | ✔️ | ✔️ | 
| I/O schema definition and validation | ❌ | ❌ | ✔️ | 
| Thorough automated model testing | ❌ | ❌ | ✔️ | 
| Debuggable server | ❌ | ❌ | ✔️ | 
| Stateless API | ❌ | ❌ | ✔️ | 

## Learn more

Want to learn more about catwalk? Here, you can find some step-by-step guides:
* [Simple set up and quick start](https://github.com/LeapBeyond/catwalk/wiki/Quick-start)
* [How to wrap an sklearn model (Jupyter Notebook)](https://github.com/LeapBeyond/catwalk/blob/master/tutorials/sklearn/catwalk_sklearn_tutorial.ipynb)
* [How to build and deploy model server images](https://github.com/LeapBeyond/catwalk/wiki/05-How-to-build-and-deploy-model-server-images)

And here you can find further explinations about different parts of catwalk:
* [The docker base image](https://github.com/LeapBeyond/catwalk/wiki/Docker-base-image)
* [Building your own model](https://github.com/LeapBeyond/catwalk/wiki/Building-your-own-model)
* [Running and testing model servers](https://github.com/LeapBeyond/catwalk/wiki/Model-servers)
* [Building and deploying model server images](https://github.com/LeapBeyond/catwalk/wiki/Model-server-images)
* [CI/CD integration](https://github.com/LeapBeyond/catwalk/wiki/CI-CD-integration)

## Licensing of Catwalk

* Software: [http://opensource.org/licenses/Apache-2.0](http://opensource.org/licenses/Apache-2.0) (c) 2019 Leap Beyond Emerging Technologies B.V. (unless otherwise stated)
* Documentation: [http://creativecommons.org/licenses/by/4.0/](http://creativecommons.org/licenses/by/4.0/) where not covered by above (c) 2019 Leap Beyond Emerging Technologies B.V. (unless otherwise stated)

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.